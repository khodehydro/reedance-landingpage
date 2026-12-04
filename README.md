# ری‌دنس | Reedance landing page

لندینگ فارسی و راست‌چین ری‌دنس، یک اپ اندرویدی برای یادگیری زبان با موسیقی. سایت استاتیک است و برای اجرا به حساب، پایگاه داده یا سرویس بیرونی نیاز ندارد.

## اجرا و انتشار

با Node.js 22.12 یا جدیدتر:

```sh
npm ci
npm run dev
npm run build
npm run preview
```

برای انتشار، خروجی `dist/` را روی یک میزبان استاتیک قرار دهید. سایت برای انتشار در ریشهٔ دامنه تنظیم شده است.

## منبع طراحی و محتوا

- رابط لندینگ با متن مشکی و طوسی و رنگ تأکیدی آبی اسپلش اندروید (`#002AFC`) طراحی شده است؛ مقدار رنگ از [منابع اندروید](https://github.com/khodehydro/reedance-android/blob/5c39f7f27abd05e4862652bde654c1c0f311e047/android/app/src/main/res/values/colors.xml) گرفته شده و پالت در `src/style.css` تنظیم می‌شود.
- [60fps.design](https://60fps.design/) مرجع طراحی اولیهٔ صفحه است؛ هیچ تصویر یا کد آن سایت بازنشر نشده است.
- ادعاهای محصول و دارایی‌های برند از [شاخهٔ اندروید](https://github.com/khodehydro/reedance-android/tree/ba9b57a3e60746d1dc41b30e10ae1643dd88e0be) بررسی شده‌اند. لوگو، تصویر استارتر و پرچم‌های انگلیس، اسپانیا، ترکیه و کرهٔ جنوبی از `android/app/src/main/res/drawable-nodpi` گرفته شده‌اند. مجوز آیکن‌های Lucide همراه فایل‌هاست.
- پرچم فرانسوی از [منابع اپ اندروید](https://github.com/khodehydro/reedance-android/blob/5c39f7f27abd05e4862652bde654c1c0f311e047/android/app/src/main/res/drawable-nodpi/flag_fr_circle.png) گرفته شده است.
- فونت لندینگ **Estedad** است (همان فونت [چکیدا](https://chekida.com/))؛ وزن‌های Regular، Bold و Black از مخزن رسمی [aminabedi68/Estedad](https://github.com/aminabedi68/Estedad) با مجوز OFL-1.1 گرفته شده‌اند و متن مجوز در `public/fonts/Estedad-OFL.txt` است.
- چیدمان شش‌ضلعی امکانات از صفحهٔ بازی واژه‌سازی اندروید الهام گرفته و عنوان و توضیح هر قابلیت را داخل همان خانه نمایش می‌دهد.
- ری‌تاک یک بخش جداست و داخل کندوهای امکانات نیست؛ کارت چت‌محور آن بر اساس بخش تمرین مکالمه (گفت‌وگوها) اپ اندروید طراحی شده و گفت‌وگوهای دسته‌بندی‌شده، پخش خط‌به‌خط، ترجمهٔ واژه‌به‌واژه، نقش‌آفرینی، لغات و گرامر هر سناریو از همان اپ گرفته شده‌اند.
- دکمه‌های دانلود به [صفحهٔ ری‌دنس در بازار](https://cafebazaar.ir/app/com.hydro.reedance) با شناسهٔ بستهٔ `com.hydro.reedance` هدایت می‌شوند.
