<div dir="rtl">

# 🇮🇷 Obsidian Persian Setup

مجموعه‌ای سبک، مینیمال و تست‌شده برای **فارسی‌سازی اصولی (RTL)** و **زیباتر کردن ظاهر نوت‌ها** در Obsidian — بدون نیاز به پلاگین‌های سنگین و باگ‌دار.

## ✨ مقایسه قبل و بعد

![مقایسه قبل و بعد ستاپ فارسی Obsidian](./assets/before-after.png)

---

## 🎨 تنظیمات ظاهری استفاده‌شده

برای رسیدن به دقیقاً همین خروجی، کنار این ۵ فایل CSS از تنظیمات زیر استفاده شده است:

| بخش | مقدار / لینک |
| --- | --- |
| **تم (Theme)** | [Things](https://github.com/colineckert/obsidian-things) *(قابل نصب مستقیم از `Settings → Appearance → Themes → Manage`)* |
| **فونت فارسی (Text & Monospace)** | [`Mikhak-FD`](https://github.com/aminabedi68/Mikhak) *(نسخه استاندارد با اعداد فارسی، سایز `17`)* |
| **رنگ تاکیدی (Accent Color)** | `#9ed6d3` |
| **راست‌چین داخلی ادیتور** | فعال (`Settings → Editor → Right-to-left (RTL)`) |

---

## 📦 فایل‌های CSS موجود در پوشه `snippets/`

هر فایل کاملاً مستقل است و می‌توانید در تنظیمات Obsidian هر کدام را جداگانه روشن یا خاموش کنید:

| فایل | توضیحات |
| --- | --- |
| [`force-rtl.css`](./snippets/force-rtl.css) | راست‌چین‌سازی متن‌ها و جدول‌ها، چپ‌چین نگه داشتن بلوک‌های کد (`Code Block`)، وسط‌چین کردن دیاگرام‌های `Mermaid`، تراز عمودی چک‌لیست‌ها، حذف خط‌خوردگی روی تسک‌های انجام‌شده و تغییر رنگ لینک‌های داخلی (`#c084fc`) |
| [`customize_table.css`](./snippets/customize_table.css) | استایل مدرن و مینیمال برای جدول‌ها با گوشه گرد، سایه نرم و هدر رنگی *(بهینه برای تم روشن)* |
| [`customize_callouts.css`](./snippets/customize_callouts.css) | ظاهر نرم‌تر و مدرن‌تر برای `Callout`ها با گوشه گرد، سایه ملایم و خط کناری نازک در سمت راست (مناسب RTL) |
| [`add-header-margin.css`](./snippets/add-header-margin.css) | ایجاد فاصله مناسب زیر تیترهای `H2` تا `H4` برای تنفس و خوانایی بهتر متن فارسی |
| [`fix-h2-border.css`](./snippets/fix-h2-border.css) | حذف خط افقی اضافی زیر تیترهای `H2` در هر دو حالت ویرایش (`Live Preview`) و خواندن (`Reading View`) |

---

## 🚀 راهنمای نصب (کمتر از ۲ دقیقه)

### ۱. نصب فونت و تم
1. فونت **[Mikhak](https://github.com/aminabedi68/Mikhak)** (نسخه `Mikhak-FD`) را دانلود و روی سیستم خود نصب کنید.
2. در Obsidian به مسیر `Settings → Appearance` بروید:
   - از بخش **Themes → Manage** تم **`Things`** را جست‌وجو و فعال کنید.
   - در بخش **Font**، هر دو گزینه **Text font** و **Monospace font** را روی `Mikhak-FD` بگذارید (سایز پیشنهادی: `17`).
   - *(اختیاری)* **Accent color** را روی `#9ed6d3` تنظیم کنید.
3. از مسیر `Settings → Editor` گزینه **Right-to-left (RTL)** را روشن کنید.

### ۲. فعال‌سازی فایل‌های CSS
1. فایل فشرده ۵ اسنیپت را با یک کلیک دانلود و استخراج کنید:  
   📥 **[دانلود مستقیم ۵ فایل CSS (`obsidian-persian-snippets.zip`)](https://github.com/alirezanick66/obsidian-persian-setup/releases/latest/download/obsidian-persian-snippets.zip)** *(یا از صفحه [Releases](https://github.com/alirezanick66/obsidian-persian-setup/releases/latest))*
2. در Obsidian به مسیر `Settings → Appearance → CSS snippets` بروید و روی آیکون پوشه (📂) کلیک کنید.
3. هر ۵ فایل `.css` استخراج‌شده را داخل این پوشه کپی کنید.
4. دکمه رفرش (🔄) را بزنید و اسنیپت‌های مورد نظر را فعال کنید.

---

## 💡 نکته برای کاربران تم تیره (Dark Mode)

چهار فایل `force-rtl.css`، `customize_callouts.css`، `add-header-margin.css` و `fix-h2-border.css` روی هر دو تم **روشن و تیره** بدون مشکل کار می‌کنند.  
فایل `customize_table.css` با پالت رنگی روشن طراحی شده؛ اگر از تم تیره استفاده می‌کنید، می‌توانید فقط این یک فایل را خاموش بگذارید یا کدهای رنگ داخلش را متناسب با تم خودتان تغییر دهید.

</div>
