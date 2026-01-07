// worker.ts
// یک فایل یکپارچه و جامع برای Cloudflare Workers — شامل:
// - انواع و پیکربندی
// - لاگ‌گیری، ریت‌لیمیت، مدیریت کاربر، هیستوری
// - توابع AI متنی (Cloudflare Ai binding-safe)
// - تولید رسانه (image/music/video) با Replicate (retry + polling + backoff)
// - پنل ادمین تلگرام پیشرفته (inline UI, commands, broadcast, templates)
// - سیستم پشتیبانی (tickets) با فوروارد به @hamid_ai_bot، ایمیل و SMS fallback
// - مدیریت اشتراک ماهیانه (شبیه‌سازی) و billing webhook ساده
// - router و export default برای Workers
//
// هشدارهای مهم:
// - هیچ توکنی داخل فایل قرار ندارد. همهٔ کلیدها باید در Bindings/ENV ست شوند.
// - برای فعال‌سازی قابلیت‌های پولی/خارجی: BOT_TOKEN, REPLICATE_API_KEY, ADMIN_ID, SENDGRID_API_KEY, TWILIO_* و غیره را اضافه کنید.
// - فایل را به صورت کامل ذخیره کنید و سپس در Cloudflare Worker تست کنید (wrangler dev).
//
// نگارش: فارسی (کامنت‌ها)
// ----------------------------------------------------------------------------

import { Ai } from '@cloudflare/ai';

// ==================== انواع و اینترفیس‌ها ====================
export interface Env {
  AI?: any;
  KV: KVNamespace;
  BOT_TOKEN?: string;
  REPLICATE_API_KEY?: string;
  ADMIN_ID?: string;
  HEALTH_CHECK_SECRET?: string;
  WEBHOOK_SECRET?: string;
  DEBUG_MODE?: string;
  SUPPORT_BOT_USERNAME?: string;
  SUPPORT_ADMIN_PHONE?: string;
  SUPPORT_ADMIN_EMAIL?: string;
  SENDGRID_API_KEY?: string;
  TWILIO_ACCOUNT_SID?: string;
  TWILIO_AUTH_TOKEN?: string;
  TWILIO_FROM?: string;
}

interface UserData {
  plan: 'free' | 'premium' | 'vip';
  used: number;
  totalUsed: number;
  blocked: boolean;
  joinDate: string;
  lastActive: string;
  version?: number;
  settings?: {
    language: string;
    historyEnabled: boolean;
    autoTranslate: boolean;
  };
  subscription?: {
    id: string;
    plan: 'premium' | 'vip';
    active: boolean;
    createdAt: number;
    expiresAt?: number;
    months?: number;
  };
}

interface ChatMessage {
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: number;
  tokens?: number;
}

interface RateLimitData {
  count: number;
  firstRequest: number;
  blockedUntil: number;
  warnings: number;
}

interface LogEntry {
  type: string;
  data: any;
  timestamp: string;
  userId?: string;
  ip?: string;
  userAgent?: string;
}

// Support ticket types
interface SupportTicketMessage {
  from: 'user' | 'admin' | 'support';
  text: string;
  ts: number;
}
interface SupportTicket {
  id: string;
  userId: string;
  subject: string;
  messages: SupportTicketMessage[];
  status: 'open' | 'pending' | 'closed';
  assignedTo?: string;
  createdAt: number;
  updatedAt: number;
}

// Broadcast item
interface BroadcastItem {
  id: string;
  message: string;
  filter?: { plan?: string; active?: boolean; inactiveDays?: number };
  createdAt: number;
  status?: 'queued' | 'sending' | 'done' | 'failed';
  attempts?: number;
  meta?: any;
}

// ==================== CONFIG ====================
const CONFIG = {
  LIMITS: {
    free: 20,
    premium: 200,
    vip: 9999
  },

  RATE_LIMIT: {
    WINDOW_MS: 60_000,
    MAX_REQUESTS: 8,
    BLOCK_DURATION_MS: 300_000,
    MAX_WARNINGS: 3
  },

  CACHE: {
    USER_TTL: 300,
    HISTORY_TTL: 2_592_000,
    LOG_TTL: 7_776_000
  },

  HISTORY: {
    MAX_MESSAGES: 15,
    MAX_AGE_MS: 7 * 24 * 60 * 60 * 1000,
    MAX_LENGTH: 800,
    MAX_TOTAL_SIZE: 50_000
  },

  REPLICATE: {
    MAX_RETRIES: 3,
    POLLING_MAX_ATTEMPTS: 60,
    INITIAL_DELAY_MS: 1000,
    MAX_DELAY_MS: 10_000,
    BACKOFF_MULTIPLIER: 1.5,
    TIMEOUT_MS: 120_000
  },

  TELEGRAM: {
    MAX_MESSAGE_LENGTH: 4096,
    MAX_CAPTION_LENGTH: 1024,
    TIMEOUT_MS: 30_000,
    RETRY_DELAY_MS: 1000,
    MAX_RETRIES: 3
  },

  AI_MODELS: {
    TEXT: '@cf/meta/llama-3-8b-instruct',
    IMAGE: undefined as any, // set in ENV/CONFIG before use (string or { version: '...' })
    MUSIC: undefined as any,
    VIDEO: undefined as any
  },

  PRICING: {
    PREMIUM_MONTHLY_USD: 4.99,
    VIP_MONTHLY_USD: 14.99
  }
};

// ==================== توابع کمکی ====================
function isValidUrl(s: string): boolean {
  try {
    const u = new URL(s);
    return u.protocol === 'http:' || u.protocol === 'https:';
  } catch {
    return false;
  }
}
function splitMessage(text: string, maxLength: number = CONFIG.TELEGRAM.MAX_MESSAGE_LENGTH): string[] {
  if (!text) return [];
  if (text.length <= maxLength) return [text];
  const chunks: string[] = [];
  let cur = '';
  for (const line of text.split('\n')) {
    if ((cur + '\n' + line).length > maxLength) {
      if (cur) chunks.push(cur);
      cur = line;
    } else cur = cur ? `${cur}\n${line}` : line;
  }
  if (cur) chunks.push(cur);
  return chunks;
}
function delay(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}
function generateId(): string {
  return Date.now().toString(36) + Math.random().toString(36).slice(2);
}
function estimateHistorySize(history: ChatMessage[]): number {
  return history.reduce((s, m) => s + (m.content?.length || 0), 0);
}

// ==================== logging ====================
async function logEvent(type: string, data: any, env: Env, userId?: string, req?: Request): Promise<void> {
  try {
    const entry: LogEntry = {
      type,
      data,
      timestamp: new Date().toISOString(),
      userId,
      ip: req?.headers.get('CF-Connecting-IP') || undefined,
      userAgent: req?.headers.get('User-Agent') || undefined
    };
    const key = `log:${Date.now()}:${generateId()}`;
    await env.KV.put(key, JSON.stringify(entry), { expirationTtl: CONFIG.CACHE.LOG_TTL });
    if (env.DEBUG_MODE === 'true') console.log('[LOG]', JSON.stringify(entry));
  } catch (err) {
    console.error('Logging error:', err);
  }
}

// ==================== Rate limit ====================
async function checkRateLimit(userId: string, env: Env): Promise<{ allowed: boolean; message?: string }> {
  try {
    const key = `rl:${userId}`;
    const now = Date.now();
    const raw = await env.KV.get(key);
    if (!raw) {
      const nd: RateLimitData = { count: 1, firstRequest: now, blockedUntil: 0, warnings: 0 };
      await env.KV.put(key, JSON.stringify(nd), { expirationTtl: Math.ceil(CONFIG.RATE_LIMIT.WINDOW_MS / 1000) });
      await logEvent('rate_limit_init', { userId }, env, userId);
      return { allowed: true };
    }
    const data = JSON.parse(raw) as RateLimitData;
    if (now < (data.blockedUntil || 0)) {
      const remaining = Math.ceil(((data.blockedUntil || 0) - now) / 60000);
      return { allowed: false, message: `⏱️ شما به مدت ${remaining} دقیقه محدود شده‌اید.` };
    }
    if (now - data.firstRequest > CONFIG.RATE_LIMIT.WINDOW_MS) {
      data.count = 1; data.firstRequest = now; data.warnings = 0;
      await env.KV.put(key, JSON.stringify(data), { expirationTtl: Math.ceil(CONFIG.RATE_LIMIT.WINDOW_MS / 1000) });
      return { allowed: true };
    }
    if (data.count >= CONFIG.RATE_LIMIT.MAX_REQUESTS) {
      data.warnings = (data.warnings || 0) + 1;
      if (data.warnings >= CONFIG.RATE_LIMIT.MAX_WARNINGS) {
        data.blockedUntil = now + CONFIG.RATE_LIMIT.BLOCK_DURATION_MS;
        await logEvent('rate_limit_blocked', { userId, warnings: data.warnings }, env, userId);
      }
      await env.KV.put(key, JSON.stringify(data), { expirationTtl: Math.ceil(CONFIG.RATE_LIMIT.BLOCK_DURATION_MS / 1000) });
      const msg = data.warnings >= CONFIG.RATE_LIMIT.MAX_WARNINGS
        ? `⚠️ شما ${data.warnings} اخطار دریافت کرده‌اید و بلاک شدید.`
        : `⚠️ ارسال زیاد (${data.count}/${CONFIG.RATE_LIMIT.MAX_REQUESTS}). لطفاً صبر کنید.`;
      return { allowed: false, message: msg };
    }
    data.count = (data.count || 0) + 1;
    await env.KV.put(key, JSON.stringify(data), { expirationTtl: Math.ceil(CONFIG.RATE_LIMIT.WINDOW_MS / 1000) });
    if (data.count >= CONFIG.RATE_LIMIT.MAX_REQUESTS - 2) await logEvent('rate_limit_warning', { userId, count: data.count }, env, userId);
    return { allowed: true };
  } catch (err) {
    console.error('Rate limit error:', err);
    return { allowed: true };
  }
}

// ==================== User management ====================
async function initUser(userId: string, env: Env): Promise<void> {
  try {
    const key = `u:${userId}`;
    const raw = await env.KV.get(key);
    if (!raw) {
      const u: UserData = {
        plan: 'free',
        used: 0,
        totalUsed: 0,
        blocked: false,
        joinDate: new Date().toISOString(),
        lastActive: new Date().toISOString(),
        version: 2,
        settings: { language: 'fa', historyEnabled: true, autoTranslate: false }
      };
      await env.KV.put(key, JSON.stringify(u), { expirationTtl: CONFIG.CACHE.USER_TTL });
      await logEvent('user_init', { userId }, env, userId);
    } else {
      const u = JSON.parse(raw) as UserData;
      if (!u.version || u.version < 2) {
        u.version = 2;
        u.settings = u.settings || { language: 'fa', historyEnabled: true, autoTranslate: false };
        await env.KV.put(key, JSON.stringify(u), { expirationTtl: CONFIG.CACHE.USER_TTL });
      }
    }
  } catch (err) {
    console.error('initUser error:', err);
    await logEvent('init_user_error', { error: String(err), userId }, env, userId);
  }
}
async function getUserData(userId: string, env: Env): Promise<UserData | null> {
  try {
    const raw = await env.KV.get(`u:${userId}`);
    if (!raw) return null;
    return JSON.parse(raw) as UserData;
  } catch (err) {
    console.error('getUserData error:', err);
    return null;
  }
}
async function updateUserData(userId: string, updates: Partial<UserData>, env: Env): Promise<void> {
  try {
    const key = `u:${userId}`;
    const raw = await env.KV.get(key);
    const base: UserData = raw ? (JSON.parse(raw) as UserData) : {
      plan: 'free', used: 0, totalUsed: 0, blocked: false, joinDate: new Date().toISOString(), lastActive: new Date().toISOString(), version: 2
    };
    const updated = { ...base, ...updates, lastActive: new Date().toISOString() };
    await env.KV.put(key, JSON.stringify(updated), { expirationTtl: CONFIG.CACHE.USER_TTL });
    await logEvent('user_update', { userId, updates }, env, userId);
  } catch (err) {
    console.error('updateUserData error:', err);
    await logEvent('update_user_error', { error: String(err), userId, updates }, env, userId);
  }
}
async function isBlocked(userId: string, env: Env): Promise<boolean> {
  try {
    const user = await getUserData(userId, env);
    return user ? Boolean(user.blocked) : false;
  } catch (err) {
    console.error('isBlocked error:', err);
    return false;
  }
}
async function blockUser(userId: string, reason: string, env: Env): Promise<void> {
  try {
    await updateUserData(userId, { blocked: true }, env);
    await logEvent('user_blocked', { userId, reason }, env, userId);
  } catch (err) {
    console.error('blockUser error:', err);
  }
}
async function unblockUser(userId: string, env: Env): Promise<void> {
  try {
    await updateUserData(userId, { blocked: false }, env);
    await logEvent('user_unblocked', { userId }, env, userId);
  } catch (err) {
    console.error('unblockUser error:', err);
  }
}
async function checkLimit(userId: string, env: Env): Promise<{ allowed: boolean; remaining: number; message?: string }> {
  try {
    let user = await getUserData(userId, env);
    if (!user) {
      await initUser(userId, env);
      user = await getUserData(userId, env) as UserData;
    }
    const limit = CONFIG.LIMITS[user.plan] ?? CONFIG.LIMITS.free;
    const used = user.used ?? 0;
    const remaining = Math.max(0, limit - used);
    if (used >= limit) {
      const message = user.plan === 'free'
        ? `⛔ محدودیت پلن رایگان پر شده.\n\n💎 برای دسترسی بیشتر: /upgrade`
        : `⛔ محدودیت پلن ${user.plan} پر شده.\nاستفاده شما: ${used}/${limit}`;
      return { allowed: false, remaining, message };
    }
    if (remaining <= Math.floor(limit * 0.2)) {
      const warning = `⚠️ تنها ${remaining} درخواست دیگر دارید.\nمحدودیت: ${used}/${limit}`;
      return { allowed: true, remaining, message: warning };
    }
    return { allowed: true, remaining };
  } catch (err) {
    console.error('checkLimit error:', err);
    return { allowed: false, remaining: 0, message: 'خطا در بررسی محدودیت' };
  }
}
async function incUsage(userId: string, env: Env, count: number = 1): Promise<void> {
  try {
    const key = `u:${userId}`;
    const raw = await env.KV.get(key);
    const base: any = raw ? JSON.parse(raw) : {
      plan: 'free', used: 0, totalUsed: 0, blocked: false, joinDate: new Date().toISOString(), lastActive: new Date().toISOString(), version: 2
    };
    base.used = (base.used || 0) + count;
    base.totalUsed = (base.totalUsed || 0) + count;
    base.lastActive = new Date().toISOString();
    await env.KV.put(key, JSON.stringify(base), { expirationTtl: CONFIG.CACHE.USER_TTL });
    const limit = CONFIG.LIMITS[base.plan] ?? CONFIG.LIMITS.free;
    if (base.used >= Math.floor(limit * 0.8)) await logEvent('user_near_limit', { userId, used: base.used, limit }, env, userId);
  } catch (err) {
    console.error('incUsage error:', err);
  }
}
async function resetDailyUsage(userId: string, env: Env): Promise<void> {
  try {
    await updateUserData(userId, { used: 0 }, env);
    await logEvent('usage_reset', { userId }, env, userId);
  } catch (err) {
    console.error('resetDailyUsage error:', err);
  }
}

// ==================== History ====================
async function getHistory(userId: string, env: Env): Promise<ChatMessage[]> {
  try {
    const raw = await env.KV.get(`h:${userId}`);
    if (!raw) return [];
    const arr = JSON.parse(raw) as ChatMessage[];
    const now = Date.now();
    const filtered = arr.filter(m => now - m.timestamp <= CONFIG.HISTORY.MAX_AGE_MS);
    const trimmed = filtered.slice(-CONFIG.HISTORY.MAX_MESSAGES * 2);
    return trimmed.sort((a, b) => a.timestamp - b.timestamp);
  } catch (err) {
    console.error('getHistory error:', err);
    return [];
  }
}
async function addMessageToHistory(userId: string, message: ChatMessage, env: Env): Promise<void> {
  try {
    const raw = await env.KV.get(`h:${userId}`);
    const history: ChatMessage[] = raw ? JSON.parse(raw) : [];
    history.push(message);
    let trimmed = history.slice(-CONFIG.HISTORY.MAX_MESSAGES * 2);
    while (estimateHistorySize(trimmed) > CONFIG.HISTORY.MAX_TOTAL_SIZE) trimmed.shift();
    await env.KV.put(`h:${userId}`, JSON.stringify(trimmed), { expirationTtl: CONFIG.CACHE.HISTORY_TTL });
  } catch (err) {
    console.error('addMessageToHistory error:', err);
  }
}
async function saveHistory(userId: string, input: string, output: string, env: Env, context?: { command?: string; tokens?: number }): Promise<void> {
  try {
    const user = await getUserData(userId, env);
    if (user?.settings?.historyEnabled === false) return;
    if (!input || !output) return;
    const timestamp = Date.now();
    const msgs: ChatMessage[] = [
      { role: 'user', content: input.substring(0, CONFIG.HISTORY.MAX_LENGTH), timestamp, tokens: context?.tokens },
      { role: 'assistant', content: output.substring(0, CONFIG.HISTORY.MAX_LENGTH), timestamp, tokens: Math.ceil(output.length / 4) }
    ];
    const raw = await env.KV.get(`h:${userId}`);
    const history: ChatMessage[] = raw ? JSON.parse(raw) : [];
    const merged = history.concat(msgs);
    const sevenDaysAgo = timestamp - CONFIG.HISTORY.MAX_AGE_MS;
    let filtered = merged.filter(m => m.timestamp > sevenDaysAgo);
    if (filtered.length > CONFIG.HISTORY.MAX_MESSAGES * 2) filtered = filtered.slice(-CONFIG.HISTORY.MAX_MESSAGES * 2);
    if (JSON.stringify(filtered).length > CONFIG.HISTORY.MAX_TOTAL_SIZE) filtered.splice(0, Math.floor(filtered.length / 2));
    await env.KV.put(`h:${userId}`, JSON.stringify(filtered), { expirationTtl: CONFIG.CACHE.HISTORY_TTL });
    await logEvent('history_saved', { userId, inputLength: input.length, outputLength: output.length, historySize: filtered.length }, env, userId);
  } catch (err) {
    console.error('saveHistory error:', err);
  }
}
async function clearHistory(userId: string, env: Env): Promise<boolean> {
  try {
    await env.KV.delete(`h:${userId}`);
    await logEvent('history_cleared', { userId }, env, userId);
    return true;
  } catch (err) {
    console.error('clearHistory error:', err);
    return false;
  }
}

// ==================== Text AI ====================
async function textAI(text: string, userId: string, env: Env, options?: { systemPrompt?: string; maxTokens?: number }): Promise<string> {
  try {
    if (!env.AI) {
      await logEvent('text_ai_skipped', { reason: 'AI binding not configured' }, env, userId);
      return '📌 سرویس هوش مصنوعی در این محیط پیکربندی نشده است.';
    }
    const ai = new Ai(env.AI);
    const history = await getHistory(userId, env);
    const recent = history.slice(-CONFIG.HISTORY.MAX_MESSAGES).map(h => ({ role: h.role, content: h.content }));
    const messages = [
      { role: 'system', content: options?.systemPrompt || 'شما یک دستیار هوش مصنوعی فارسی هستید. پاسخ‌های دقیق و مودبانه بدهید.' },
      ...recent,
      { role: 'user', content: text.substring(0, 2000) }
    ];
    const response = await ai.run(CONFIG.AI_MODELS.TEXT, { messages, max_tokens: options?.maxTokens || 1000, temperature: 0.7, top_p: 0.9 });
    let result = (response as any)?.response || (response as any)?.description || '';
    result = String(result || '').replace(/[\x00-\x09\x0B\x0C\x0E-\x1F\x7F]/g, '').trim();
    if (!result) result = 'متأسفانه پاسخی دریافت نشد. لطفاً دوباره تلاش کنید.';
    await logEvent('text_ai_used', { userId, inputLength: text.length, outputLength: result.length }, env, userId);
    return result;
  } catch (err: any) {
    console.error('textAI error:', err);
    await logEvent('text_ai_error', { userId, error: String(err) }, env, userId);
    const msg = (err?.message || '').toLowerCase();
    if (msg.includes('timeout')) return '⏳ زمان پاسخ‌دهی به پایان رسید. لطفاً دوباره تلاش کنید.';
    if (msg.includes('quota')) return '📊 محدودیت سهمیه AI. لطفاً چند دقیقه دیگر تلاش کنید.';
    return '❌ خطا در پردازش متن. لطفاً بعداً تلاش کنید.';
  }
}

// ==================== Media (Replicate) — resilient implementation ====================
type MediaType = 'image' | 'music' | 'video';

function formatMediaError(type: MediaType, err: any): { userMessage: string; logMessage: string } {
  const msg = String(err?.message || err || 'unknown_error').toLowerCase();
  const baseUser = type === 'image' ? '❌ خطا در تولید تصویر.'
    : type === 'music' ? '❌ خطا در تولید موسیقی.'
    : '❌ خطا در تولید ویدئو.';
  if (msg.includes('quota')) return { userMessage: `${baseUser} محدودیت سهمیه سرور رخ داده است. لطفاً بعداً تلاش کنید.`, logMessage: 'quota' };
  if (msg.includes('timeout') || msg.includes('polling timeout') || msg.includes('overall timeout')) return { userMessage: `${baseUser} زمان عملیات به پایان رسید. لطفاً دوباره تلاش کنید.`, logMessage: 'timeout' };
  if (msg.includes('unauthorized') || msg.includes('401') || msg.includes('forbidden') || msg.includes('403')) return { userMessage: `${baseUser} مشکل دسترسی به سرویس خارجی وجود دارد (احراز هویت).`, logMessage: 'auth_error' };
  if (msg.includes('rate') || msg.includes('429') || msg.includes('too many')) return { userMessage: `${baseUser} سرویس خارجی محدودیت نرخ را اعمال کرده است. لطفاً بعداً تلاش کنید.`, logMessage: 'rate_limited' };
  return { userMessage: `${baseUser} خطایی پیش آمد. لطفاً بعداً تلاش کنید یا با پشتیبانی تماس بگیرید.`, logMessage: msg };
}

async function mediaAI(input: { prompt: string; type: MediaType }, userId: string, env: Env): Promise<{ success: boolean; message: string; url?: string; error_code?: string }> {
  const type = input.type;
  try {
    const key = env.REPLICATE_API_KEY;
    if (!key) {
      await logEvent('media_ai_skipped', { reason: 'REPLICATE_API_KEY not set', input }, env, userId);
      return { success: false, message: `📌 سرویس تولید ${type} پیکربندی نشده است.`, error_code: 'no_replicate_key' };
    }
    let modelCfg: any = (type === 'image' ? CONFIG.AI_MODELS.IMAGE : type === 'music' ? CONFIG.AI_MODELS.MUSIC : CONFIG.AI_MODELS.VIDEO);
    if (!modelCfg) return { success: false, message: `مدل ${type} برای تولید تنظیم نشده است.`, error_code: 'no_model_config' };
    const apiUrl = 'https://api.replicate.com/v1/predictions';
    let attempt = 0;
    function extractOutputUrl(pred: any): string | undefined {
      const out = pred.output;
      if (!out) return undefined;
      if (typeof out === 'string') return out;
      if (Array.isArray(out) && out.length > 0) {
        const first = out[0];
        if (typeof first === 'string') return first;
        if (first?.url) return first.url;
        if (first?.image) return first.image;
      }
      if (pred.result && typeof pred.result === 'string') return pred.result;
      return undefined;
    }
    while (attempt < CONFIG.REPLICATE.MAX_RETRIES) {
      attempt += 1;
      try {
        const body: any = typeof modelCfg === 'string' ? { input: { prompt: input.prompt } } : { version: modelCfg.version || modelCfg, input: { prompt: input.prompt } };
        const createResp = await fetch(apiUrl, {
          method: 'POST',
          headers: { Authorization: `Token ${key}`, 'Content-Type': 'application/json', Accept: 'application/json' },
          body: JSON.stringify(body)
        });
        const createText = await createResp.text().catch(() => '');
        let prediction: any;
        try { prediction = createText ? JSON.parse(createText) : null; } catch { prediction = createText; }
        if (!createResp.ok) {
          await logEvent('replicate_create_error', { status: createResp.status, body: createText, attempt, input }, env, userId);
          if (createResp.status === 401 || createResp.status === 403) return { success: false, message: `❌ خطای احراز هویت با سرویس تولید ${type}. کلید دسترسی را بررسی کنید.`, error_code: 'auth_error' };
          if (createResp.status === 429) return { success: false, message: `⚠️ سرویس تولید ${type} به دلیل محدودیت نرخ پاسخ نمی‌دهد. لطفاً بعداً تلاش کنید.`, error_code: 'rate_limited' };
          if (attempt >= CONFIG.REPLICATE.MAX_RETRIES) return { success: false, message: `❌ خطا در ایجاد درخواست تولید ${type}. (${createResp.status})`, error_code: 'create_failed' };
          await delay(CONFIG.REPLICATE.INITIAL_DELAY_MS * attempt);
          continue;
        }
        prediction = prediction || {};
        const predictionId = prediction.id || (prediction as any)?.prediction?.id;
        if (!predictionId) {
          await logEvent('replicate_no_id', { prediction, attempt, input }, env, userId);
          if (attempt >= CONFIG.REPLICATE.MAX_RETRIES) return { success: false, message: `❌ خطا در دریافت شناسهٔ پردازش.`, error_code: 'no_prediction_id' };
          await delay(CONFIG.REPLICATE.INITIAL_DELAY_MS * attempt);
          continue;
        }
        let pollAttempts = 0;
        const start = Date.now();
        while (prediction.status === 'starting' || prediction.status === 'processing' || prediction.status === 'queued') {
          if (++pollAttempts > CONFIG.REPLICATE.POLLING_MAX_ATTEMPTS) throw new Error('polling timeout');
          const wait = Math.min(CONFIG.REPLICATE.INITIAL_DELAY_MS * Math.pow(CONFIG.REPLICATE.BACKOFF_MULTIPLIER, pollAttempts - 1), CONFIG.REPLICATE.MAX_DELAY_MS);
          await delay(wait);
          const pollResp = await fetch(`${apiUrl}/${predictionId}`, { headers: { Authorization: `Token ${key}`, Accept: 'application/json' } });
          const pollText = await pollResp.text().catch(() => '');
          try {
            prediction = pollText ? JSON.parse(pollText) : prediction;
          } catch {
            await logEvent('replicate_poll_parse_error', { pollText, predictionId, pollStatus: pollResp.status }, env, userId);
            throw new Error(`Replicate poll parse failed: ${pollResp.status}`);
          }
          if (Date.now() - start > CONFIG.REPLICATE.TIMEOUT_MS) throw new Error('overall timeout');
        }
        if (prediction.status === 'succeeded') {
          const outputUrl = extractOutputUrl(prediction);
          if (!outputUrl) {
            await logEvent('replicate_no_output_url', { prediction }, env, userId);
            return { success: false, message: `❌ تولید ${type} با خطا مواجه شد: خروجی معتبر دریافت نشد.`, error_code: 'no_output' };
          }
          await logEvent('media_generated', { userId, input, outputUrl, predictionId }, env, userId);
          return { success: true, message: `${type} ساخته شد.`, url: outputUrl };
        } else {
          const errMsg = prediction?.error || `status:${prediction.status}`;
          await logEvent('media_generation_failed', { userId, input, attempt, prediction }, env, userId);
          if (attempt >= CONFIG.REPLICATE.MAX_RETRIES) {
            const fm = formatMediaError(type, errMsg);
            await logEvent('media_final_error', { userId, type, err: fm.logMessage }, env, userId);
            return { success: false, message: fm.userMessage, error_code: fm.logMessage?.toString?.() || 'generation_failed' };
          }
          await delay(CONFIG.REPLICATE.INITIAL_DELAY_MS * attempt);
        }
      } catch (innerErr: any) {
        await logEvent('media_ai_try_error', { userId, type, attempt, error: String(innerErr) }, env, userId);
        if (attempt >= CONFIG.REPLICATE.MAX_RETRIES) {
          const fm = formatMediaError(type, innerErr);
          await logEvent('media_final_error', { userId, type, err: fm.logMessage }, env, userId);
          return { success: false, message: fm.userMessage, error_code: fm.logMessage?.toString?.() || 'final_error' };
        }
        const backoff = Math.min(CONFIG.REPLICATE.INITIAL_DELAY_MS * Math.pow(CONFIG.REPLICATE.BACKOFF_MULTIPLIER, attempt - 1), CONFIG.REPLICATE.MAX_DELAY_MS);
        await delay(backoff);
      }
    }
    return { success: false, message: '❌ خطا در تولید رسانه پس از چند تلاش.', error_code: 'max_retries_exceeded' };
  } catch (err) {
    console.error('mediaAI fatal error:', err);
    await logEvent('media_ai_error_unhandled', { userId, input, error: String(err) }, env, userId);
    const fm = formatMediaError(input.type, err);
    return { success: false, message: fm.userMessage, error_code: fm.logMessage?.toString?.() || 'unhandled' };
  }
}

// ==================== handleMediaRequest endpoint ====================
export async function handleMediaRequest(request: Request, env: Env): Promise<Response> {
  try {
    if (request.method !== 'POST') return new Response(JSON.stringify({ ok: false, error: 'method_not_allowed' }), { status: 405, headers: { 'Content-Type': 'application/json' } });
    const body = await request.json().catch(() => null);
    if (!body) return new Response(JSON.stringify({ ok: false, error: 'bad_request' }), { status: 400, headers: { 'Content-Type': 'application/json' } });
    const type = (body.type as MediaType) || 'image';
    const prompt = String(body.prompt || '');
    const userId = String(body.user || 'anonymous');
    await ensureSubscription(userId, env);
    const user = await getUserData(userId, env);
    if (user?.blocked) return new Response(JSON.stringify({ ok: false, error: 'blocked' }), { status: 403, headers: { 'Content-Type': 'application/json' } });
    const limitCheck = await checkLimit(userId, env);
    if (!limitCheck.allowed) return new Response(JSON.stringify({ ok: false, error: limitCheck.message }), { status: 429, headers: { 'Content-Type': 'application/json' } });
    const plan = user?.plan || 'free';
    if (type === 'video' && plan !== 'vip') return new Response(JSON.stringify({ ok: false, error: 'video_only_vip' }), { status: 403, headers: { 'Content-Type': 'application/json' } });
    if (type === 'music' && plan === 'free') return new Response(JSON.stringify({ ok: false, error: 'music_premium_plus' }), { status: 403, headers: { 'Content-Type': 'application/json' } });
    const res = await mediaAI({ prompt, type }, userId, env);
    if (res.success && res.url) {
      await saveHistory(userId, `generate:${type}:${prompt}`, `generated:${res.url}`, env);
      await incUsage(userId, env, 1);
      return new Response(JSON.stringify({ ok: true, url: res.url, message: res.message }), { status: 200, headers: { 'Content-Type': 'application/json' } });
    } else {
      return new Response(JSON.stringify({ ok: false, error: res.message, code: res.error_code }), { status: 500, headers: { 'Content-Type': 'application/json' } });
    }
  } catch (err) {
    console.error('handleMediaRequest fatal error:', err);
    await logEvent('media_request_fatal', { error: String(err) }, env);
    return new Response(JSON.stringify({ ok: false, error: 'internal_error' }), { status: 500, headers: { 'Content-Type': 'application/json' } });
  }
}

// ==================== Telegram helpers ====================
const TELEGRAM_SEND_DELAY_MS = 250;
const TELEGRAM_API_BASE = (token?: string) => token ? `https://api.telegram.org/bot${token}` : null;

async function telegramFetch(env: Env, method: string, path: string, body?: any): Promise<any> {
  const token = env.BOT_TOKEN;
  if (!token) {
    await logEvent('telegram_skipped', { reason: 'BOT_TOKEN not set', method, path, body }, env);
    return null;
  }
  const base = TELEGRAM_API_BASE(token);
  if (!base) return null;
  const url = `${base}/${path}`;
  const opts: RequestInit = { method: method.toUpperCase(), headers: { 'Content-Type': 'application/json' }, body: body ? JSON.stringify(body) : undefined };
  let attempt = 0;
  const maxRetries = 3;
  while (attempt < maxRetries) {
    try {
      const res = await fetch(url, opts);
      const txt = await res.text();
      try { return JSON.parse(txt); } catch { return txt; }
    } catch (err) {
      attempt++;
      const backoff = 200 * Math.pow(2, attempt);
      await delay(backoff);
      if (attempt >= maxRetries) {
        console.error('telegramFetch error:', err);
        await logEvent('telegram_fetch_error', { err: String(err), method, path, attempt }, env);
        throw err;
      }
    }
  }
  return null;
}

async function sendTelegramMessage(chatId: number | string, text: string, env: Env, opts?: { parse_mode?: string; reply_markup?: any }): Promise<any> {
  try {
    const payload: any = { chat_id: chatId, text, disable_web_page_preview: true, ...opts };
    const res = await telegramFetch(env, 'post', 'sendMessage', payload);
    await delay(TELEGRAM_SEND_DELAY_MS);
    return res;
  } catch (err) {
    console.error('sendTelegramMessage error:', err);
    await logEvent('send_telegram_error', { chatId, text: text?.substring?.(0, 200), error: String(err) }, env);
    return null;
  }
}

async function sendTelegramPhoto(chatId: number | string, photoUrl: string, caption: string | undefined, env: Env): Promise<any> {
  try {
    const payload: any = { chat_id: chatId, photo: photoUrl, caption: caption?.substring(0, CONFIG.TELEGRAM.MAX_CAPTION_LENGTH), parse_mode: 'HTML' };
    const res = await telegramFetch(env, 'post', 'sendPhoto', payload);
    await delay(TELEGRAM_SEND_DELAY_MS);
    return res;
  } catch (err) {
    console.error('sendTelegramPhoto error:', err);
    await logEvent('send_telegram_photo_error', { chatId, photoUrl, error: String(err) }, env);
    return null;
  }
}

async function telegramAnswerCallback(callbackId: string, text: string, env: Env): Promise<void> {
  try {
    const token = env.BOT_TOKEN;
    if (!token) return;
    const url = `https://api.telegram.org/bot${token}/answerCallbackQuery`;
    await fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ callback_query_id: callbackId, text, show_alert: false }) });
  } catch (err) {
    console.error('telegramAnswerCallback error:', err);
  }
}

async function telegramEditMessageReplyMarkup(chatId: number | string, messageId: number | undefined, reply_markup: any, env: Env): Promise<void> {
  try {
    if (!messageId) return;
    const token = env.BOT_TOKEN;
    if (!token) return;
    const url = `https://api.telegram.org/bot${token}/editMessageReplyMarkup`;
    await fetch(url, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ chat_id: chatId, message_id: messageId, reply_markup }) });
  } catch (err) {
    console.error('telegramEditMessageReplyMarkup error:', err);
  }
}

// ==================== Admin panel (inline) and commands ====================
const ADMIN_PANEL_PREFIX = 'admin:';
const TEMPLATE_PREFIX = 'tpl:';
const BROADCAST_QUEUE_KEY = 'broadcast:queue';

function adminCallbackData(action: string, userId: string, extra?: string): string {
  return `${ADMIN_PANEL_PREFIX}${action}:${encodeURIComponent(userId)}${extra ? ':' + encodeURIComponent(extra) : ''}`;
}
function parseAdminCallback(data: string): { action: string; userId: string; extra?: string } | null {
  try {
    if (!data.startsWith(ADMIN_PANEL_PREFIX)) return null;
    const payload = data.slice(ADMIN_PANEL_PREFIX.length);
    const parts = payload.split(':').map(p => decodeURIComponent(p));
    return { action: parts[0], userId: parts[1], extra: parts.slice(2).join(':') || undefined };
  } catch {
    return null;
  }
}

async function buildInlineUserPanel(userId: string, env: Env): Promise<{ text: string; reply_markup: any }> {
  const user = await getUserData(userId, env);
  const sub = (user as any)?.subscription;
  const lines: string[] = [];
  if (!user) lines.push(`کاربر ${userId} یافت نشد.`);
  else {
    lines.push(`👤 کاربر: ${userId}`);
    lines.push(`پلن: ${user.plan}`);
    if (sub && sub.active) {
      const exp = sub.expiresAt ? new Date(sub.expiresAt).toLocaleString() : 'نامشخص';
      lines.push(`اشتراک: ${sub.plan} — انقضا: ${exp}`);
    }
    lines.push(`استفاده امروز: ${user.used ?? 0}`);
    lines.push(`آخرین فعالیت: ${user.lastActive ?? 'نامشخص'}`);
    lines.push(`مسدود: ${user.blocked ? 'بله' : 'خیر'}`);
  }
  const text = lines.join('\n');
  const buttons = [
    [{ text: '🔒 بلاک', callback_data: adminCallbackData('block', userId) }, { text: '🔓 آن‌بلاک', callback_data: adminCallbackData('unblock', userId) }],
    [{ text: '📦 تنظیم پلن', callback_data: adminCallbackData('setplan_menu', userId) }, { text: '📅 اشتراک', callback_data: adminCallbackData('sub_menu', userId) }],
    [{ text: '📝 مشاهده هیستوری', callback_data: adminCallbackData('view_history', userId) }],
    [{ text: '💬 پیشنهاد پاسخ (AI)', callback_data: adminCallbackData('suggest_reply', userId) }],
    [{ text: '⚠️ حذف کاربر (غیرفعال)', callback_data: adminCallbackData('delete_user', userId) }]
  ];
  return { text, reply_markup: { inline_keyboard: buttons } };
}

async function handleAdminCallback(update: any, env: Env): Promise<void> {
  try {
    const callbackQuery = update.callback_query;
    if (!callbackQuery) return;
    const data = callbackQuery.data;
    const from = callbackQuery.from;
    const chatId = callbackQuery.message?.chat?.id;
    const messageId = callbackQuery.message?.message_id;
    const adminId = env.ADMIN_ID ? Number(env.ADMIN_ID) : null;
    if (!adminId || adminId !== from.id) {
      await sendTelegramMessage(chatId, '⛔ شما دسترسی ادمین ندارید.', env);
      return;
    }
    const parsed = parseAdminCallback(data);
    if (!parsed) { await sendTelegramMessage(chatId, '❗ دادهٔ callback نامعتبر.', env); return; }
    const { action, userId, extra } = parsed;

    if (action === 'block') { await blockUser(userId, `blocked by admin ${from.id}`, env); await sendTelegramMessage(chatId, `✅ کاربر ${userId} بلاک شد.`, env); await telegramAnswerCallback(callbackQuery.id, 'کاربر بلاک شد', env); return; }
    if (action === 'unblock') { await unblockUser(userId, env); await sendTelegramMessage(chatId, `✅ کاربر ${userId} آن‌بلاک شد.`, env); await telegramAnswerCallback(callbackQuery.id, 'کاربر آن‌بلاک شد', env); return; }
    if (action === 'setplan_menu') {
      const kb = { inline_keyboard: [[{ text: 'free', callback_data: adminCallbackData('setplan:free', userId) }, { text: 'premium', callback_data: adminCallbackData('setplan:premium', userId) }], [{ text: 'vip', callback_data: adminCallbackData('setplan:vip', userId) }]] };
      await telegramEditMessageReplyMarkup(chatId, messageId, kb, env); await telegramAnswerCallback(callbackQuery.id, 'لطفاً پلن را انتخاب کنید', env); return;
    }
    if (action.startsWith('setplan')) {
      const plan = action.split('setplan:')[1] || extra;
      if (!plan) { await sendTelegramMessage(chatId, '❗ پلن نامعتبر است.', env); } else { await updateUserData(userId, { plan: plan as any }, env); await sendTelegramMessage(chatId, `✅ پلن ${userId} به ${plan} تغییر کرد.`, env); await telegramAnswerCallback(callbackQuery.id, 'پلن تنظیم شد', env); }
      return;
    }
    if (action === 'sub_menu') {
      const kb = { inline_keyboard: [[{ text: 'اشتراک یک ماهه (premium)', callback_data: adminCallbackData('subscribe:premium:1', userId) }], [{ text: 'اشتراک 1 ماهه (vip)', callback_data: adminCallbackData('subscribe:vip:1', userId) }], [{ text: 'لغو اشتراک', callback_data: adminCallbackData('cancel_sub', userId) }], [{ text: 'وضعیت اشتراک', callback_data: adminCallbackData('sub_status', userId) }]] };
      await telegramEditMessageReplyMarkup(chatId, messageId, kb, env); await telegramAnswerCallback(callbackQuery.id, 'عملیات اشتراک را انتخاب کنید', env); return;
    }
    if (action.startsWith('subscribe')) {
      const parts = action.split('subscribe:')[1]?.split(':') || (extra ? extra.split(':') : []);
      const plan = parts[0] as 'premium' | 'vip';
      const months = Number(parts[1] || 1) || 1;
      const r = await createSubscriptionRecord(userId, plan, months, env);
      await sendTelegramMessage(chatId, r.message, env); await telegramAnswerCallback(callbackQuery.id, 'اشتراک ثبت شد', env); return;
    }
    if (action === 'cancel_sub') { const r = await cancelSubscription(userId, env); await sendTelegramMessage(chatId, r.message, env); await telegramAnswerCallback(callbackQuery.id, 'درخواست لغو ثبت شد', env); return; }
    if (action === 'sub_status') { const s = await getSubscriptionStatus(userId, env); const msg = s ? (s.active ? `📦 اشتراک ${s.plan}, انقضا: ${s.expiresAt ? new Date(s.expiresAt).toLocaleString() : 'نامشخص'}` : 'ℹ️ اشتراکی فعال نیست') : '❗ کاربر یافت نشد.'; await sendTelegramMessage(chatId, msg, env); await telegramAnswerCallback(callbackQuery.id, 'وضعیت ارسال شد', env); return; }
    if (action === 'view_history') { const history = await getHistory(userId, env); const preview = history.slice(-6).map(h => `${new Date(h.timestamp).toLocaleString()} [${h.role}]: ${h.content.substring(0, 120)}`).join('\n\n') || 'هیچ تاریخچه‌ای موجود نیست.'; await sendTelegramMessage(chatId, `🕘 تاریخچه آخر:\n\n${preview}`, env); await telegramAnswerCallback(callbackQuery.id, 'تاریخچه ارسال شد', env); return; }

    if (action === 'suggest_reply') {
      await telegramAnswerCallback(callbackQuery.id, 'در حال تولید پاسخ...', env);
      const histPreview = (await getHistory(userId, env)).slice(-6).map(h => ({ role: h.role, content: h.content }));
      const lastUser = histPreview.reverse().find(h => h.role === 'user')?.content || '';
      const prompt = `کاربر: ${lastUser}\nلطفاً یک پاسخ مودبانه و جامع و فارسی بده که مناسب ارسال در تلگرام باشد.`;
      const suggestion = await textAI(prompt, userId, env);
      const kb = { inline_keyboard: [[{ text: 'ارسال پاسخ', callback_data: adminCallbackData('send_suggestion', userId + ':' + encodeURIComponent(suggestion)) }], [{ text: 'ویرایش و ارسال', callback_data: adminCallbackData('edit_and_send', userId + ':' + encodeURIComponent(suggestion)) }], [{ text: 'لغو', callback_data: adminCallbackData('cancel', userId) }]] };
      await sendTelegramMessage(chatId, `💡 پیشنهاد پاسخ:\n\n${suggestion}`, env, { reply_markup: kb });
      return;
    }
    if (action.startsWith('send_suggestion')) {
      const parts = (action.split('send_suggestion:')[1] || extra || '').split(':');
      const enc = parts.slice(1).join(':') || parts[0];
      const suggestion = decodeURIComponent(enc || '');
      await sendTelegramMessage(userId, suggestion, env);
      await sendTelegramMessage(chatId, '✅ پیام ارسال شد.', env);
      await telegramAnswerCallback(callbackQuery.id, 'پیام ارسال شد', env);
      return;
    }
    if (action === 'delete_user') { await sendTelegramMessage(chatId, `⚠️ حذف واقعی غیرفعال است. برای پاکسازی کامل از دستور مخصوص استفاده کنید.`, env); await telegramAnswerCallback(callbackQuery.id, 'حذف غیرفعال است', env); return; }

    await sendTelegramMessage(chatId, 'دستور نامعلوم یا درحال پیاده‌سازی.', env); await telegramAnswerCallback(callbackQuery.id, 'دستور نامعلوم', env);
  } catch (err) {
    console.error('handleAdminCallback error:', err);
    await logEvent('admin_callback_error', { error: String(err) }, env);
  }
}

// ==================== Templates (KV) ====================
async function addTemplate(name: string, text: string, env: Env): Promise<boolean> {
  try { const key = `${TEMPLATE_PREFIX}${name}`; await env.KV.put(key, text); await logEvent('template_added', { name }, env); return true; } catch (err) { console.error('addTemplate error:', err); return false; }
}
async function listTemplates(env: Env): Promise<{ name: string; text: string }[]> {
  try { const list = await env.KV.list({ prefix: TEMPLATE_PREFIX, limit: 100 }); const out: any[] = []; for (const k of list.keys || []) { const raw = await env.KV.get(k.name); out.push({ name: k.name.replace(TEMPLATE_PREFIX, ''), text: raw || '' }); } return out; } catch (err) { console.error('listTemplates error:', err); return []; }
}
async function removeTemplate(name: string, env: Env): Promise<boolean> { try { const key = `${TEMPLATE_PREFIX}${name}`; await env.KV.delete(key); await logEvent('template_removed', { name }, env); return true; } catch (err) { console.error('removeTemplate error:', err); return false; } }

// ==================== Broadcast queue (KV-based) ====================
async function enqueueBroadcast(item: BroadcastItem, env: Env): Promise<void> {
  try { const raw = await env.KV.get(BROADCAST_QUEUE_KEY); const arr: BroadcastItem[] = raw ? JSON.parse(raw) : []; arr.push(item); await env.KV.put(BROADCAST_QUEUE_KEY, JSON.stringify(arr)); await logEvent('broadcast_enqueued', { id: item.id, meta: item.meta }, env); } catch (err) { console.error('enqueueBroadcast error:', err); }
}
async function dequeueBroadcastBatch(batchSize: number, env: Env): Promise<BroadcastItem[]> {
  try { const raw = await env.KV.get(BROADCAST_QUEUE_KEY); if (!raw) return []; const arr: BroadcastItem[] = JSON.parse(raw) as BroadcastItem[]; const batch = arr.slice(0, batchSize); const remaining = arr.slice(batchSize); await env.KV.put(BROADCAST_QUEUE_KEY, JSON.stringify(remaining)); return batch; } catch (err) { console.error('dequeueBroadcastBatch error:', err); return []; }
}
async function processBroadcastBatch(batchSize: number, env: Env): Promise<{ processed: number; errors: number }> {
  let processed = 0; let errors = 0;
  const items = await dequeueBroadcastBatch(batchSize, env);
  for (const it of items) {
    try {
      let cursor: string | undefined = undefined;
      do {
        const page = await env.KV.list({ prefix: 'u:', limit: 200, cursor });
        cursor = (page as any).cursor;
        for (const k of page.keys) {
          const uid = k.name.replace(/^u:/, '');
          const raw = await env.KV.get(k.name);
          const u: any = raw ? JSON.parse(raw) : null;
          if (!u) continue;
          if (it.filter?.plan && u.plan !== it.filter.plan) continue;
          if (it.filter?.active !== undefined) { const active = Boolean(u.subscription?.active); if (it.filter.active !== active) continue; }
          await sendTelegramMessage(uid, it.message, env);
          processed++;
          await delay(TELEGRAM_SEND_DELAY_MS);
        }
      } while (cursor);
      await logEvent('broadcast_item_processed', { id: it.id, processed }, env);
    } catch (err) { console.error('processBroadcastBatch item error:', err); errors++; await logEvent('broadcast_item_error', { id: it.id, error: String(err) }, env); }
  }
  return { processed, errors };
}

// ==================== Diagnostics / Metrics endpoint ====================
async function runDiagnostics(env: Env): Promise<{ ok: boolean; details: any }> {
  const details: any = {};
  try {
    try { const tkey = `_diag:${generateId()}`; await env.KV.put(tkey, '1', { expirationTtl: 10 }); const v = await env.KV.get(tkey); details.kv = v === '1' ? 'ok' : 'fail'; } catch (e) { details.kv = 'error'; }
    try { if (env.BOT_TOKEN) { const res = await fetch(`https://api.telegram.org/bot${env.BOT_TOKEN}/getMe`); const j = await res.json().catch(() => null); details.telegram = j?.ok ? { ok: true, bot: j.result.username } : { ok: false, status: res.status }; } else details.telegram = 'not_configured'; } catch (e) { details.telegram = 'error'; }
    try { if (env.REPLICATE_API_KEY) { const r = await fetch('https://api.replicate.com/v1/', { method: 'GET', headers: { Authorization: `Token ${env.REPLICATE_API_KEY}` } }); details.replicate = r.ok ? 'reachable' : `status:${r.status}`; } else details.replicate = 'not_configured'; } catch (e) { details.replicate = 'error'; }
    details.ai = env.AI ? 'bound' : 'not_bound';
    return { ok: true, details };
  } catch (err) { console.error('runDiagnostics error:', err); return { ok: false, details: { error: String(err) } }; }
}

export async function adminMetricsEndpoint(request: Request, env: Env): Promise<Response> {
  try {
    const url = new URL(request.url);
    const adminQuery = url.searchParams.get('admin') || '';
    if (env.ADMIN_ID && adminQuery !== String(env.ADMIN_ID)) return new Response(JSON.stringify({ ok: false, error: 'unauthorized' }), { status: 401, headers: { 'Content-Type': 'application/json' } });
    const diag = await runDiagnostics(env);
    const usersList = await env.KV.list({ prefix: 'u:', limit: 1000 });
    const usersCount = usersList.keys?.length || 0;
    const queueRaw = await env.KV.get(BROADCAST_QUEUE_KEY);
    const queueLen = queueRaw ? JSON.parse(queueRaw).length : 0;
    const payload = { ok: true, usersCount, broadcastQueue: queueLen, diagnostics: diag.details };
    return new Response(JSON.stringify(payload), { status: 200, headers: { 'Content-Type': 'application/json' } });
  } catch (err) { console.error('adminMetricsEndpoint error:', err); return new Response(JSON.stringify({ ok: false, error: 'internal_error' }), { status: 500, headers: { 'Content-Type': 'application/json' } }); }
}

// ==================== Subscription (simulated) ====================
async function ensureSubscription(userId: string, env: Env): Promise<void> {
  try {
    const key = `u:${userId}`; const raw = await env.KV.get(key); if (!raw) return;
    const user = JSON.parse(raw) as any; const now = Date.now();
    if (user.subscription && user.subscription.expiresAt) { if (now > user.subscription.expiresAt) { user.plan = 'free'; user.subscription.active = false; await env.KV.put(key, JSON.stringify(user), { expirationTtl: CONFIG.CACHE.USER_TTL }); await logEvent('subscription_expired', { userId, prev: user.subscription }, env, userId); } }
  } catch (err) { console.error('ensureSubscription error:', err); }
}
async function createSubscriptionRecord(userId: string, plan: 'premium' | 'vip', months: number, env: Env): Promise<{ ok: boolean; message: string }> {
  try {
    const now = Date.now(); const expiresAt = now + months * 30 * 24 * 60 * 60 * 1000;
    const sub = { plan, type: 'monthly', months, createdAt: now, expiresAt, active: true, id: `sub_${generateId()}` };
    await env.KV.put(`s:${userId}:${sub.id}`, JSON.stringify(sub), { expirationTtl: Math.ceil((expiresAt - now) / 1000) });
    const raw = await env.KV.get(`u:${userId}`); const user = raw ? (JSON.parse(raw) as any) : null;
    if (user) { user.plan = plan; user.subscription = sub; await env.KV.put(`u:${userId}`, JSON.stringify(user), { expirationTtl: CONFIG.CACHE.USER_TTL }); } else {
      const newUser: any = { plan, used: 0, totalUsed: 0, blocked: false, joinDate: new Date().toISOString(), lastActive: new Date().toISOString(), version: 2, settings: { language: 'fa', historyEnabled: true, autoTranslate: false }, subscription: sub };
      await env.KV.put(`u:${userId}`, JSON.stringify(newUser), { expirationTtl: CONFIG.CACHE.USER_TTL });
    }
    await logEvent('subscription_created', { userId, sub }, env, userId);
    return { ok: true, message: `اشتراک ${plan} برای ${months} ماه ثبت شد (شبیه‌سازی).` };
  } catch (err) { console.error('createSubscriptionRecord error:', err); return { ok: false, message: 'خطا در ثبت اشتراک' }; }
}
async function cancelSubscription(userId: string, env: Env): Promise<{ ok: boolean; message: string }> {
  try {
    const raw = await env.KV.get(`u:${userId}`); if (!raw) return { ok: false, message: 'کاربر یافت نشد' };
    const user: any = JSON.parse(raw); if (!user.subscription || !user.subscription.active) return { ok: false, message: 'اشتراکی فعال نیست' };
    user.subscription.active = false; user.plan = 'free'; await env.KV.put(`u:${userId}`, JSON.stringify(user), { expirationTtl: CONFIG.CACHE.USER_TTL }); await logEvent('subscription_cancelled', { userId, sub: user.subscription }, env, userId); return { ok: true, message: 'اشتراک لغو شد و به پلن رایگان بازگشتید.' };
  } catch (err) { console.error('cancelSubscription error:', err); return { ok: false, message: 'خطا در لغو اشتراک' }; }
}
async function getSubscriptionStatus(userId: string, env: Env): Promise<{ active: boolean; plan?: string; expiresAt?: number } | null> {
  try {
    const raw = await env.KV.get(`u:${userId}`); if (!raw) return null; const user: any = JSON.parse(raw); const sub = user.subscription || null; if (!sub) return { active: false }; return { active: Boolean(sub.active), plan: sub.plan, expiresAt: sub.expiresAt };
  } catch (err) { console.error('getSubscriptionStatus error:', err); return null; }
}

// ==================== Support tickets ====================
const SUPPORT_PREFIX = 'support:ticket:';
const SUPPORT_BOT_DEFAULT = '@hamid_ai_bot';
function SUPPORT_ADMIN_CONTACT(env?: Env) { return { phone: env?.SUPPORT_ADMIN_PHONE || '09378038736', email: env?.SUPPORT_ADMIN_EMAIL || 'hamidreza.as2019@gmail.com' }; }

async function createSupportTicket(userId: string, subject: string, initialMessage: string, env: Env): Promise<SupportTicket | null> {
  try {
    const id = generateId(); const now = Date.now();
    const ticket: SupportTicket = { id, userId, subject: subject || 'درخواست پشتیبانی', messages: [{ from: 'user', text: initialMessage || '', ts: now }], status: 'open', createdAt: now, updatedAt: now };
    await env.KV.put(`${SUPPORT_PREFIX}${id}`, JSON.stringify(ticket)); await logEvent('support_ticket_created', { ticketId: id, userId, subject }, env, userId); return ticket;
  } catch (err) { console.error('createSupportTicket error:', err); await logEvent('support_create_error', { error: String(err), userId, subject }, env, userId); return null; }
}
async function getSupportTicket(ticketId: string, env: Env): Promise<SupportTicket | null> { try { const raw = await env.KV.get(`${SUPPORT_PREFIX}${ticketId}`); if (!raw) return null; return JSON.parse(raw) as SupportTicket; } catch (err) { console.error('getSupportTicket error:', err); return null; } }
async function addMessageToTicket(ticketId: string, from: SupportTicketMessage['from'], text: string, env: Env): Promise<boolean> { try { const ticket = await getSupportTicket(ticketId, env); if (!ticket) return false; const now = Date.now(); ticket.messages.push({ from, text, ts: now }); ticket.updatedAt = now; if (ticket.status === 'closed') ticket.status = 'pending'; await env.KV.put(`${SUPPORT_PREFIX}${ticketId}`, JSON.stringify(ticket)); await logEvent('support_ticket_message_added', { ticketId, from }, env, ticket.userId); return true; } catch (err) { console.error('addMessageToTicket error:', err); return false; } }
async function listSupportTickets(env: Env, opts?: { status?: string; limit?: number }): Promise<SupportTicket[]> {
  try { const page = await env.KV.list({ prefix: SUPPORT_PREFIX, limit: opts?.limit ?? 100 }); const out: SupportTicket[] = []; for (const k of page.keys || []) { try { const raw = await env.KV.get(k.name); if (!raw) continue; const t = JSON.parse(raw) as SupportTicket; if (opts?.status && t.status !== opts.status) continue; out.push(t); } catch {} } out.sort((a, b) => b.updatedAt - a.updatedAt); return out; } catch (err) { console.error('listSupportTickets error:', err); return []; }
async function closeSupportTicket(ticketId: string, env: Env): Promise<boolean> { try { const ticket = await getSupportTicket(ticketId, env); if (!ticket) return false; ticket.status = 'closed'; ticket.updatedAt = Date.now(); await env.KV.put(`${SUPPORT_PREFIX}${ticketId}`, JSON.stringify(ticket)); await logEvent('support_ticket_closed', { ticketId }, env, ticket.userId); return true; } catch (err) { console.error('closeSupportTicket error:', err); return false; } }
async function assignSupportTicket(ticketId: string, assignee: string, env: Env): Promise<boolean> { try { const ticket = await getSupportTicket(ticketId, env); if (!ticket) return false; ticket.assignedTo = assignee; ticket.updatedAt = Date.now(); await env.KV.put(`${SUPPORT_PREFIX}${ticketId}`, JSON.stringify(ticket)); await logEvent('support_ticket_assigned', { ticketId, assignee }, env, ticket.userId); return true; } catch (err) { console.error('assignSupportTicket error:', err); return false; } }

// Email & SMS helpers (SendGrid / Twilio fallback to KV)
async function sendEmailNotification(toEmail: string, subject: string, body: string, env: Env): Promise<boolean> {
  try {
    const apiKey = env.SENDGRID_API_KEY;
    if (!apiKey) {
      const key = `outbox:email:${generateId()}`; await env.KV.put(key, JSON.stringify({ toEmail, subject, body, ts: Date.now() })); await logEvent('email_queued_kv', { toEmail, subject }, env); return false;
    }
    const payload = { personalizations: [{ to: [{ email: toEmail }] }], from: { email: SUPPORT_ADMIN_CONTACT(env).email }, subject, content: [{ type: 'text/plain', value: body }] };
    const res = await fetch('https://api.sendgrid.com/v3/mail/send', { method: 'POST', headers: { Authorization: `Bearer ${apiKey}`, 'Content-Type': 'application/json' }, body: JSON.stringify(payload) });
    if (!res.ok) { const txt = await res.text().catch(() => ''); await logEvent('sendgrid_error', { status: res.status, text: txt }, env); return false; }
    await logEvent('email_sent', { toEmail, subject }, env); return true;
  } catch (err) { console.error('sendEmailNotification error:', err); await logEvent('email_send_exception', { error: String(err) }, env); return false; }
}
async function sendSmsNotification(toPhone: string, message: string, env: Env): Promise<boolean> {
  try {
    const sid = env.TWILIO_ACCOUNT_SID; const token = env.TWILIO_AUTH_TOKEN; const from = env.TWILIO_FROM;
    if (!sid || !token || !from) { const key = `outbox:sms:${generateId()}`; await env.KV.put(key, JSON.stringify({ toPhone, message, ts: Date.now() })); await logEvent('sms_queued_kv', { toPhone, message: message.substring(0, 200) }, env); return false; }
    const url = `https://api.twilio.com/2010-04-01/Accounts/${sid}/Messages.json`; const body = new URLSearchParams({ To: toPhone, From: from, Body: message });
    const res = await fetch(url, { method: 'POST', headers: { Authorization: 'Basic ' + btoa(`${sid}:${token}`), 'Content-Type': 'application/x-www-form-urlencoded' }, body: body.toString() });
    if (!res.ok) { const txt = await res.text().catch(() => ''); await logEvent('twilio_error', { status: res.status, text: txt }, env); return false; }
    await logEvent('sms_sent', { toPhone }, env); return true;
  } catch (err) { console.error('sendSmsNotification error:', err); await logEvent('sms_send_exception', { error: String(err) }, env); return false; }
}

async function forwardToSupportBot(ticket: SupportTicket, env: Env): Promise<void> {
  try {
    const supportHandle = env.SUPPORT_BOT_USERNAME || SUPPORT_BOT_DEFAULT;
    const adminContact = SUPPORT_ADMIN_CONTACT(env);
    const summaryLines = [`📩 تیکت جدید: ${ticket.id}`, `👤 کاربر: ${ticket.userId}`, `🕘 زمان: ${new Date(ticket.createdAt).toLocaleString()}`, `📌 موضوع: ${ticket.subject}`, `---`, `آخرین پیام:\n${ticket.messages[ticket.messages.length - 1]?.text?.substring(0, 800) || ''}`, `---`, `📞 تماس: ${adminContact.phone}`, `✉️ ایمیل: ${adminContact.email}`];
    const text = summaryLines.join('\n');
    try { await sendTelegramMessage(supportHandle, text, env); await logEvent('support_forwarded_to_handle', { ticketId: ticket.id, to: supportHandle }, env, ticket.userId); } catch (err) { console.error('forwardToSupportBot direct error:', err); await logEvent('support_forward_failed_handle', { ticketId: ticket.id, error: String(err) }, env, ticket.userId); }
    try { if (env.ADMIN_ID) await sendTelegramMessage(Number(env.ADMIN_ID), `Ticket ${ticket.id} forwarded to support. Summary:\n\n${text}`, env); } catch (err) { console.error('forwardToSupportBot to ADMIN error:', err); }
    try { await sendEmailNotification(adminContact.email, `New Support Ticket ${ticket.id}`, text, env); } catch (err) { console.error('forwardToSupportBot email error:', err); }
    try { const shortMsg = `New ticket ${ticket.id} from ${ticket.userId}. See admin panel.`; await sendSmsNotification(adminContact.phone, shortMsg, env); } catch (err) { console.error('forwardToSupportBot sms error:', err); }
  } catch (err) { console.error('forwardToSupportBot error:', err); }
}

// ==================== Webhook handlers: Telegram webhook & routing ====================
function verifyTelegramSecret(request: Request, env: Env): boolean {
  const secret = env.WEBHOOK_SECRET; if (!secret) return true; const header = request.headers.get('X-Telegram-Bot-Api-Secret-Token') || request.headers.get('x-telegram-bot-api-secret-token'); return header === secret;
}

export async function handleTelegramWebhook(request: Request, env: Env): Promise<Response> {
  try {
    if (request.method !== 'POST') return new Response('ok', { status: 200 });
    if (!verifyTelegramSecret(request, env)) { await logEvent('telegram_webhook_bad_secret', {}, env); return new Response('unauthorized', { status: 401 }); }
    const body = await request.text(); let update: any; try { update = JSON.parse(body); } catch { update = null; }
    if (!update) { await logEvent('telegram_webhook_invalid_json', { raw: body.slice(0, 200) }, env); return new Response('ok', { status: 200 }); }
    // handle callback_query separately
    if (update.callback_query) { await handleAdminCallback(update, env); return new Response('ok', { status: 200 }); }
    // message handling
    const message = update.message || update.edited_message || update.callback_query?.message;
    const chat = message?.chat;
    const from = update.message?.from || update.edited_message?.from || update.callback_query?.from;
    if (!message || !from) return new Response('ok', { status: 200 });
    const chatId = chat.id; const userId = from.id; const text = (message.text || '').trim();
    await initUser(String(userId), env);
    if (text.startsWith('/')) {
      const parts = text.split(' '); const cmd = parts[0]; const args = parts.slice(1);
      if (cmd === '/start') { const welcome = 'سلام! من ربات مدیریت و پشتیبانی هستم. برای دستورات /help را بزنید.'; await sendTelegramMessage(chatId, welcome, env); return new Response('ok', { status: 200 }); }
      if (cmd === '/help') { const help = `دستورات:\n/start\n/help\n/support <msg>\n\nادمین: /stats /users /get_user /block /unblock /reset /broadcast`; await sendTelegramMessage(chatId, help, env); return new Response('ok', { status: 200 }); }
      if (cmd === '/support') { await handleUserSupportCommand(chatId, userId, text, env); return new Response('ok', { status: 200 }); }
      // admin commands (via text) handled by handleAdminCommand
      const adminResp = await handleAdminCommand(cmd, args, userId, env);
      if (adminResp) await sendTelegramMessage(chatId, adminResp, env);
      return new Response('ok', { status: 200 });
    }
    // non-command message: route to AI
    const aiResponse = await textAI(text, String(userId), env);
    await saveHistory(String(userId), text, aiResponse, env, { tokens: undefined });
    await incUsage(String(userId), env, 1);
    await sendTelegramMessage(chatId, aiResponse, env);
    return new Response('ok', { status: 200 });
  } catch (err) {
    console.error('handleTelegramWebhook error:', err);
    await logEvent('telegram_webhook_error', { error: String(err) }, env);
    return new Response('ok', { status: 200 });
  }
}

// ==================== Admin command handler (text-based) ====================
async function handleAdminCommand(command: string, args: string[], fromId: number, env: Env): Promise<string | null> {
  try {
    const adminId = env.ADMIN_ID ? Number(env.ADMIN_ID) : null;
    const cmd = command.toLowerCase();
    if (cmd === '/stats') {
      const list = await env.KV.list({ prefix: 'u:', limit: 1000 }); const userCount = list.keys?.length ?? 0;
      return `📊 آمار:\n- تعداد کاربران ثبت‌شده (حداکثر نمایش 1000): ${userCount}\n- تاریخ سرور: ${new Date().toISOString()}`;
    }
    if (cmd === '/users') {
      const limit = Math.min(50, Number(args[0]) || 20); const found = await env.KV.list({ prefix: 'u:', limit }); const lines: string[] = [];
      for (const key of found.keys) { try { const raw = await env.KV.get(key.name); const u: UserData = raw ? JSON.parse(raw) : null; if (u) lines.push(`${key.name.replace(/^u:/, '')} — plan:${u.plan} used:${u.used}/${CONFIG.LIMITS[u.plan] ?? CONFIG.LIMITS.free}`); } catch {} }
      if (lines.length === 0) return '👥 هیچ کاربری یافت نشد.'; return `👥 کاربران (نمایش ${lines.length}):\n` + lines.join('\n');
    }
    if (cmd === '/get_user') { const target = args[0]; if (!target) return '❗ شناسه کاربر را وارد کنید: /get_user <userId>'; const raw = await env.KV.get(`u:${target}`); if (!raw) return '❗ کاربر یافت نشد.'; return `ℹ️ کاربر ${target}:\n` + JSON.stringify(JSON.parse(raw), null, 2); }
    if (cmd === '/block') { if (adminId !== fromId) return '⛔ فقط ادمین.'; const target = args[0]; if (!target) return '❗ /block <userId>'; await blockUser(target, 'blocked by admin command', env); return `✅ کاربر ${target} بلاک شد.`; }
    if (cmd === '/unblock') { if (adminId !== fromId) return '⛔ فقط ادمین.'; const target = args[0]; if (!target) return '❗ /unblock <userId>'; await unblockUser(target, env); return `✅ کاربر ${target} آن‌بلاک شد.`; }
    if (cmd === '/reset') { if (adminId !== fromId) return '⛔ فقط ادمین.'; const target = args[0]; if (!target) return '❗ /reset <userId>'; await resetDailyUsage(target, env); return `♻️ محدودیت روزانه کاربر ${target} ریست شد.`; }
    if (cmd === '/setplan') { if (adminId !== fromId) return '⛔ فقط ادمین.'; const target = args[0]; const plan = args[1] as any; if (!target || !plan) return '❗ /setplan <userId> <free|premium|vip>'; await updateUserData(target, { plan }, env); return `✅ پلن ${target} به ${plan} تغییر کرد.`; }
    if (cmd === '/subscribe') { if (adminId !== fromId) return '⛔ فقط ادمین.'; const target = args[0]; const plan = args[1] as ('premium' | 'vip'); const months = Number(args[2] || 1); if (!target || !plan) return '❗ /subscribe <userId> <premium|vip> <months>'; const r = await createSubscriptionRecord(target, plan, months, env); return r.message; }
    if (cmd === '/cancel_sub') { if (adminId !== fromId) return '⛔ فقط ادمین.'; const target = args[0]; if (!target) return '❗ /cancel_sub <userId>'; const r = await cancelSubscription(target, env); return r.message; }
    if (cmd === '/sub_status') { const target = args[0] || String(fromId); const s = await getSubscriptionStatus(target, env); if (!s) return '❗ کاربر یا اشتراک یافت نشد.'; if (!s.active) return 'ℹ️ اشتراکی فعال نیست.'; const expires = s.expiresAt ? new Date(s.expiresAt).toLocaleString() : 'نامشخص'; return `📦 اشتراک: ${s.plan}\nفعال: ${s.active}\nانقضا: ${expires}`; }
    if (cmd === '/broadcast') {
      if (adminId !== fromId) return '⛔ فقط ادمین.'; const message = args.join(' '); if (!message) return '❗ متن لازم است: /broadcast <message>'; const item: BroadcastItem = { id: generateId(), message, createdAt: Date.now(), status: 'queued', attempts: 0 }; await enqueueBroadcast(item, env); return `✅ پیام در صف قرار گرفت. id:${item.id}`; }
    if (cmd === '/tickets') { return await (async () => { const status = args[0] || 'open'; const tickets = await listSupportTickets(env, { status: status === 'all' ? undefined : status, limit: 50 }); if (tickets.length === 0) return `ℹ️ هیچ تیکتی با فیلتر '${status}' یا��ت نشد.`; const lines = tickets.map(t => `${t.id} — ${t.subject} — ${t.status} — user:${t.userId} — updated:${new Date(t.updatedAt).toLocaleString()}`); return `📂 تیکت‌ها:\n` + lines.join('\n'); })(); }
    return null;
  } catch (err) {
    console.error('handleAdminCommand error:', err);
    await logEvent('admin_command_error', { command, args, error: String(err) }, env, String(fromId));
    return '❌ خطا در اجرای دستور ادمین.';
  }
}

// ==================== Payment webhook (simulated) ====================
export async function paymentWebhook(request: Request, env: Env): Promise<Response> {
  try {
    if (request.method !== 'POST') return new Response('ok', { status: 200 });
    const secret = env.HEALTH_CHECK_SECRET; if (secret) { const header = request.headers.get('x-payment-secret'); if (header !== secret) return new Response('unauthorized', { status: 401 }); }
    const body = await request.json().catch(() => null); if (!body) return new Response('bad_request', { status: 400 });
    const { userId, plan, months, status } = body; if (!userId || !plan || !months) return new Response('bad_request', { status: 400 });
    if (status === 'paid') { const r = await createSubscriptionRecord(String(userId), plan === 'vip' ? 'vip' : 'premium', Number(months), env); return new Response(JSON.stringify({ ok: r.ok, message: r.message }), { status: 200, headers: { 'Content-Type': 'application/json' } }); } else { await logEvent('payment_failed', { body }, env, String(userId)); return new Response(JSON.stringify({ ok: false, message: 'payment_failed' }), { status: 200, headers: { 'Content-Type': 'application/json' } }); }
  } catch (err) { console.error('paymentWebhook error:', err); await logEvent('payment_webhook_error', { error: String(err) }, env); return new Response('internal_error', { status: 500 }); }
}

// ==================== Router & default fetch ====================
export async function handleRequest(request: Request, env: Env): Promise<Response> {
  try {
    const url = new URL(request.url);
    const userId = url.searchParams.get('user') || 'anonymous';
    const rl = await checkRateLimit(userId, env); if (!rl.allowed) return new Response(JSON.stringify({ ok: false, error: rl.message }), { status: 429, headers: { 'Content-Type': 'application/json' } });
    await initUser(userId, env);
    const msg: ChatMessage = { role: 'user', content: 'سلام! این یک پیام تست است.', timestamp: Date.now() }; await addMessageToHistory(userId, msg, env);
    return new Response(JSON.stringify({ ok: true, user: await getUserData(userId, env), history: await getHistory(userId, env) }), { status: 200, headers: { 'Content-Type': 'application/json' } });
  } catch (err) { console.error('Handler error:', err); return new Response(JSON.stringify({ ok: false, error: 'internal_error' }), { status: 500, headers: { 'Content-Type': 'application/json' } }); }
}

export async function router(request: Request, env: Env): Promise<Response> {
  try {
    const url = new URL(request.url);
    const path = url.pathname;
    if (path.startsWith('/telegram/webhook')) return await handleTelegramWebhook(request, env);
    if (path === '/api/media') return await handleMediaRequest(request, env);
    if (path === '/payment/webhook') return await paymentWebhook(request, env);
    if (path === '/admin/metrics') return await adminMetricsEndpoint(request, env);
    if (path === '/support') {
      // simple support endpoint: POST { userId, subject, message }
      if (request.method !== 'POST') return new Response('method_not_allowed', { status: 405 });
      const body = await request.json().catch(() => null); if (!body) return new Response('bad_request', { status: 400 });
      const { userId, subject, message } = body; if (!userId || !message) return new Response('bad_request', { status: 400 });
      const t = await createSupportTicket(String(userId), subject || 'web support', message, env); if (!t) return new Response(JSON.stringify({ ok: false, message: 'error' }), { status: 500, headers: { 'Content-Type': 'application/json' } });
      await forwardToSupportBot(t, env); return new Response(JSON.stringify({ ok: true, ticketId: t.id }), { status: 200, headers: { 'Content-Type': 'application/json' } });
    }
    if (path === '/' || path.startsWith('/api')) return await handleRequest(request, env);
    return new Response(JSON.stringify({ ok: true, info: 'worker running', path }), { status: 200, headers: { 'Content-Type': 'application/json' } });
  } catch (err) { console.error('router error:', err); await logEvent('router_error', { error: String(err) }, env); return new Response('internal_error', { status: 500 }); }
}

export default {
  async fetch(request: Request, env: Env, ctx?: any) {
    return router(request, env);
  }
};
