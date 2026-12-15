# Phase 7 — Cloud Background Monitoring

এই Worker Cloudflare Cron Trigger দিয়ে প্রতি ৫ মিনিটে Binance USDⓈ-M crypto USDT perpetual মার্কেটের Top 30 স্ক্যান করে। GitHub Pages বা ফোনের ব্রাউজার খোলা থাকার প্রয়োজন নেই।

## কী করে
- Top 30 eligible USDT crypto perpetuals নির্বাচন করে (stablecoin bases ও non-crypto underlyings বাদ)।
- 1H/4H price momentum, 1H volume surge, OI 1H/4H, funding ও taker buy/sell বিশ্লেষণ করে।
- KV-তে সর্বশেষ scan ও 30-minute alert cooldown রাখে।
- Telegram credentials সেট করা থাকলে threshold alert পাঠায়।
- `/health`, `/latest`, `/status` read-only endpoint দেয়।

## Cloudflare-এ একবার সেটআপ
1. Cloudflare account খুলে Workers & Pages-এ যাও।
2. Workers & Pages → KV → Create namespace; নাম দাও `MONITOR_KV`।
3. namespace ID কপি করে `wrangler.toml`-এর `REPLACE_WITH_CLOUDFLARE_KV_NAMESPACE_ID` বদলাও।
4. Worker deploy করো (GitHub repo থেকে Direct Upload অথবা Wrangler CLI)। Root হিসেবে এই repo নির্বাচন করে `worker.js` এবং `wrangler.toml` ব্যবহার করো।
5. Worker → Settings → Variables and Secrets-এ `TELEGRAM_BOT_TOKEN` ও `TELEGRAM_CHAT_ID` secret যোগ করো। Telegram alert না চাইলে এগুলো বাদ দিতে পারো; scan তবুও চলবে।
6. Worker → Settings → Triggers → Cron Triggers-এ `*/5 * * * *` আছে নিশ্চিত করো। Wrangler config দিয়ে deploy করলে এটি স্বয়ংক্রিয়ভাবে সেট হবে।
7. `https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev/health` খুলে `ok:true` দেখো। প্রথম Cron scan-এর পর `/latest`-এ ডেটা আসবে।

## Telegram Bot প্রস্তুত
1. Telegram-এ `@BotFather` খুলে `/newbot` পাঠাও; পাওয়া token Worker Secret `TELEGRAM_BOT_TOKEN`-এ দাও।
2. নিজের Bot-এ Start চাপো এবং একটি message পাঠাও।
3. `https://api.telegram.org/bot<TOKEN>/getUpdates` খুলে নিজের chat-এর `chat.id` বের করো; Worker Secret `TELEGRAM_CHAT_ID`-এ দাও। Token কাউকে পাঠাবে না এবং GitHub-এ commit করবে না।

## সীমাবদ্ধতা ও নিরাপত্তা
- এটি background market-data monitoring; trade execution করে না।
- Binance public market data ব্যবহার করে; API key প্রয়োজন নেই। API limits ও upstream outage হলে scan ব্যর্থ হতে পারে; Cron পরের নির্ধারিত সময়ে আবার চেষ্টা করবে।
- Cron নির্ধারিত সময়ে চলে, কিন্তু delivery exact-second guarantee নয়। Cloudflare Cron Trigger UTC-তে চলে।
- Telegram secret শুধু Cloudflare Secrets-এ রাখবে; কখনো HTML/JavaScript বা GitHub repo-তে নয়।
- প্রথমে `/health` ও `/latest` পরীক্ষা করে তারপর Telegram secrets যোগ করো।

Official docs: Cloudflare Cron Triggers https://developers.cloudflare.com/workers/configuration/cron-triggers/ ; KV https://developers.cloudflare.com/kv/concepts/kv-bindings/ ; Telegram Bot API https://core.telegram.org/bots/api
