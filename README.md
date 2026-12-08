# Blue Worker

Blue Worker یک پنل مدیریت روی Cloudflare Workers است که با D1 کار می‌کند و برای مدیریت کاربران لوکال و اتصال آن‌ها به پنل Sanaei/3x-ui ساخته شده است.

## قابلیت‌ها

- مدیریت کاربران لوکال، حجم، زمان، وضعیت و لینک اشتراک
- اتصال و همگام‌سازی با Sanaei/3x-ui بدون تغییر ترافیک، حجم، تاریخ انقضا یا حذف کلاینت‌های Sanaei
- افزودن خودکار اشتراک لوکال به کلاینت Sanaei از طریق external subscription
- کانفیگ مستقیم و چندموقعیتی، fragment/FinalMask، ECH و اثر انگشت TLS
- تغییر کلی کاربران و لیست یکپارچه IP تمیز
- اسکنر IP تمیز داخل پنل و صفحه عمومی `/scanner`
- پشتیبان‌گیری و بازیابی اطلاعات پنل
- رابط فارسی، واکنش‌گرا و مناسب موبایل، تبلت و دسکتاپ

## نصب خودکار

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/paliparsa/BlueWorkers)

1. روی دکمه **Deploy to Cloudflare** بزنید.
2. حساب GitHub و Cloudflare خود را وصل کنید.
3. نام Worker و دیتابیس D1 را تأیید کنید. مقدارهای پیش‌فرض `blue-worker` و `blue-worker-db` هستند.
4. نصب را شروع کنید. Cloudflare ریپو را در GitHub شما می‌سازد، D1 را ایجاد و به Worker متصل می‌کند و Workers Builds را برای دیپلوی خودکار فعال می‌کند.
5. بعد از پایان نصب، آدرس زیر را باز کنید و رمز مدیر پنل را تعیین کنید:

```text
https://<worker-name>.<your-subdomain>.workers.dev/panel
```

ساخت جدول‌های D1 در اولین اجرای پنل به‌صورت خودکار انجام می‌شود و نیازی به ساخت دستی دیتابیس، binding یا secret برای نصب پایه نیست.

## نصب از Fork

1. این ریپو را در GitHub خود Fork کنید.
2. در Cloudflare به **Workers & Pages → Create application → Import a repository** بروید.
3. Fork خود را انتخاب کنید.
4. تنظیمات زیر را استفاده کنید:

```text
Production branch: main
Build command: npm run check
Deploy command: npx wrangler deploy
Root directory: /
```

5. دیپلوی را شروع کنید و سپس `/panel` را برای تعیین رمز مدیر باز کنید.

## آپدیت

اگر با دکمه نصب کرده‌اید یا از Fork استفاده می‌کنید، ریپوی خود را با ریپوی اصلی Sync کنید. Workers Builds نسخه جدید را خودکار دیپلوی می‌کند و اطلاعات D1 و کاربران حفظ می‌شوند.

## نکته‌ها

- رمز مدیر را بلافاصله بعد از نصب تعیین کنید.
- اطلاعات اتصال Sanaei/3x-ui بعد از ورود، داخل تنظیمات پنل وارد می‌شود.
- برای انتقال پنل قبلی، ابتدا از پنل قبلی پشتیبان بگیرید، نصب جدید را کامل کنید، پشتیبان را بازیابی کنید و فقط بعد از بررسی نهایی پنل قبلی را خاموش کنید.
- رمزها و توکن‌ها را داخل ریپو یا فایل‌های پروژه قرار ندهید.
