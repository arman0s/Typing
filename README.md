# سایت آموزش تایپ ده‌انگشتی

## ساختار
- `dist/` ← **پوشه‌ی آماده‌ی انتشار**. همین را روی هاست آپلود کنید.
- `src/lessons.json` ← همه‌ی درس‌ها (فارسی و انگلیسی). هر درس: `[مرحله، حروف فارسی، حروف انگلیسی، عنوان، راهنما، نوع، زبان‌اختصاصی]`
  (نوع: خالی=تمرین حروف، `rev` مرور، `words`، `sent`، `test`، `info`، `cap`، `capsent`)
- `src/articles.json` ← مقاله‌ها (slug, title, desc, body به‌صورت HTML)
- `src/learn.template.html` ← خود اپ تمرین؛ `src/site.css` ← ظاهر صفحه‌های معرفی
- `src/static/` ← فونت، آیکن‌ها، manifest و تصویر اشتراک‌گذاری (og.png)
- `build.py` ← ساخت سایت از روی فایل‌های بالا

## ساخت مجدد (بعد از هر تغییر)
```
SITE_URL=https://your-domain.ir python3 build.py
```
`SITE_URL` را حتماً آدرس واقعی دامنه بگذارید (برای canonical، sitemap و اشتراک‌گذاری). نسخه‌ی کش آفلاین هم خودکار عوض می‌شود.

## افزودن محتوا
- مقاله‌ی جدید: یک آیتم به `src/articles.json` اضافه کنید و build بگیرید.
- درس جدید: به `src/lessons.json` اضافه کنید (ترتیب مهم است؛ درس‌های هر مرحله کنار هم باشند).

## انتشار
فقط روی **HTTPS**: GitHub Pages، Cloudflare Pages، Netlify یا هر هاست با SSL. بعد از انتشار، `sitemap.xml` را در Google Search Console ثبت کنید.
تست محلی: `cd dist && python3 -m http.server 8000`

## نکته‌ها
- پیشرفت کاربران فقط در مرورگر خودشان ذخیره می‌شود.
- متن‌های نمونه (FAQ، توضیحات) را با نظر خودتان ویرایش کنید: در `build.py`.
