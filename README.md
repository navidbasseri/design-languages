# زبان‌های طراحی

مخزن زبان‌های طراحی — هر زبان با نام، نسخه، توکن‌های رنگ، فونت‌ها، قواعد و نمونهٔ اجراشده‌اش در اینجا ثبت می‌شود تا مرجع ثابت و قابل استناد همهٔ طراحی‌های بعدی باشد.

## زبان‌ها

| زبان | نسخه | نمونهٔ کاربردی | توضیح کوتاه | پوشه |
|---|---|---|---|---|
| کاغذی و پژوهشی | ۱ و ۲ (پیشرفته) | محصول نظرسنجی | زبانی برگرفته از صفحهٔ چاپی پژوهش: کاغذ کرم، جوهر، یک لهجهٔ زعفرانی؛ داده قهرمان صفحه است. | [`paper-editorial/`](./paper-editorial/) |
| روشن ولی نو | ۱٫۰ | محصول نظرسنجی | زبانی روشن و امروزی: آلویی و کهربایی، گوشه‌های بریدهٔ زاویه‌دار، حاشیه‌های ضخیم و سایه‌های تخت. | [`bright-but-new/`](./bright-but-new/) |
| چهار مکعب | ۱٫۰ | وب‌سایت سازمانی | چهار مکعبِ توپر دور باغی مرکزی با یک حوض؛ چهار مکعب، چهار مرحله‌اند: ایده، پژوهش، توسعه، محصول. | [`four-cubes/`](./four-cubes/) |

فهرست کامل و به‌روزِ ورودی‌ها، همراه با نمونه‌های اجراشده، در [`archive/index.html`](./archive/index.html) نگه داشته می‌شود.

## ساختار مخزن

```text
design-languages/
├── README.md                  # همین سند
├── paper-editorial/
│   ├── README.md              # مشخصات کامل زبان «کاغذی و پژوهشی» (نسخهٔ ۱ و ۲)
│   ├── sample.html            # نمونهٔ اجراشده: صفحهٔ سؤال + نتایج زنده
│   └── screenshots/           # sample-top.png (نمای ۱۴۴۰×۹۰۰ از بالای صفحه) و sample-full.png (نمای کامل صفحه)
├── bright-but-new/
│   ├── README.md              # مشخصات کامل زبان «روشن ولی نو»
│   ├── sample.html            # نمونهٔ اجراشده: صفحهٔ سؤال + نتایج زنده
│   └── screenshots/           # sample-top.png و sample-full.png
├── four-cubes/
│   ├── README.md              # مشخصات کامل زبان «چهار مکعب»
│   ├── sample.html            # نمونهٔ اجراشده: سربرگ و معرفی وب‌سایت سازمانی
│   └── screenshots/           # sample-top.png و sample-full.png
└── archive/
    ├── index.html             # آرشیو زبان‌های طراحی — دفتر ثبت همهٔ زبان‌ها
    └── screenshots/           # archive-top.png (نمای ۱۴۴۰×۹۰۰ از بالای آرشیو) و archive-full.png (نمای کامل صفحه)
```

## مشاهدهٔ نمونه‌ها

برای مشاهدهٔ هر نمونه، کافی است فایل `sample.html` (یا `archive/index.html`) را در مرورگر باز فرمایید؛ هیچ مرحلهٔ ساختی لازم نیست. نمونه‌ها خودکفا هستند و فونت‌ها در بیشتر آن‌ها به‌صورت داخلی در خود صفحه میزبانی می‌شوند؛ تنها نمونهٔ «کاغذی و پژوهشی» فونت‌های وزیرمتن و نسخ را از شبکهٔ توزیع گوگل (Google Fonts) بارگذاری می‌کند و برای نمایش درست به اینترنت نیاز دارد.

## تصویر نمونه‌ها

اسکرین‌شات‌ها از نسخهٔ نهاییِ پاک‌سازی‌شدهٔ نمونه‌ها گرفته شده‌اند (۱۴۴۰×۹۰۰ برای نمای بالای صفحه، و نمای کامل صفحه):

| زبان | نمای بالای صفحه | نمای کامل صفحه |
|---|---|---|
| کاغذی و پژوهشی | [`paper-editorial/screenshots/sample-top.png`](./paper-editorial/screenshots/sample-top.png) | [`paper-editorial/screenshots/sample-full.png`](./paper-editorial/screenshots/sample-full.png) |
| روشن ولی نو | [`bright-but-new/screenshots/sample-top.png`](./bright-but-new/screenshots/sample-top.png) | [`bright-but-new/screenshots/sample-full.png`](./bright-but-new/screenshots/sample-full.png) |
| چهار مکعب | [`four-cubes/screenshots/sample-top.png`](./four-cubes/screenshots/sample-top.png) | [`four-cubes/screenshots/sample-full.png`](./four-cubes/screenshots/sample-full.png) |
| آرشیو | [`archive/screenshots/archive-top.png`](./archive/screenshots/archive-top.png) | [`archive/screenshots/archive-full.png`](./archive/screenshots/archive-full.png) |

نکته: صفحهٔ آرشیو ۱۸٬۳۵۰ پیکسل ارتفاع دارد و نمای کامل آن به سقف ۱۶٬۰۰۰ پیکسلِ ابزارِ اسکرین‌شات رسیده است؛ انتهای صفحه (جای خالی «زبان بعدی» و پانوشت) در `archive-full.png` نیست و برای دیدن آن باید خودِ `archive/index.html` را باز کرد.

## چند نکته

- همهٔ داده‌های به‌کاررفته در نمونه‌ها، **دادهٔ نمونه** هستند و با برچسب «دادهٔ نمونه» مشخص شده‌اند؛ هیچ دادهٔ واقعی در آن‌ها نیست.
- اعداد و متن‌ها فارسی و راست‌به‌چپ نوشته شده‌اند.
- زبان تازه‌ای که طراحی شود، با همین قالب در آرشیو ثبت می‌شود تا ترتیب و مرجعیت دفتر حفظ شود.
