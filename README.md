# 📘 کتاب جامع LPIC-1 (فارسی)

مجموعه‌ای کامل، عمیق و ساختاریافته از یادداشت‌های آموزشی برای آمادگی آزمون‌های **LPIC-1** (کد آزمون‌های `101-500` و `102-500`)، نوشته‌شده به زبان فارسی و مطابق با آخرین نسخه‌ی رسمی سرفصل (v5.0) مؤسسه‌ی [LPI](https://www.lpi.org).

این پروژه با الهام از دوره‌ی آموزشی **جادی (Jadi)** شروع شد، اما با هدف ارائه‌ی توضیحات عمیق‌تر، مفهومی‌تر، و همراه با مثال‌های عملی روی سیستم واقعی گسترش پیدا کرد.

---

## ✨ ویژگی‌های این پروژه

- ✅ پوشش کامل **هر ۴۲ زیرمبحث رسمی** آزمون‌های 101 و 102 (Topic 101 تا 110)
- ✅ ساختار یکسان و منظم برای هر درس:
  - مفهوم کلی و دلیل وجودی هر موضوع
  - مثال‌های واقعی و کاربردی روی سیستم
  - دستورات کامل همراه با توضیح
  - نکات ویژه‌ی آزمون (Exam Tips)
  - تمرین عملی امن
  - جدول خلاصه برای مرور سریع
  - مایندمپ متنی برای جمع‌بندی بصری
- ✅ هشدارهای امنیتی صریح قبل از هر دستور خطرناک (`rm -rf`, `dd`, `mkfs`, و...)
- ✅ فرمت **Markdown** برای استفاده مستقیم در Obsidian یا هر ابزار یادداشت‌برداری دیگر
- ✅ خروجی آماده به‌صورت **EPUB** و **PDF** برای مطالعه آفلاین

---

## 📂 ساختار پوشه‌ها

```
├── 101.x-*.md          # Topic 101 — System Architecture
├── 102.x-*.md          # Topic 102 — Linux Installation & Package Management
├── 103.x-*.md          # Topic 103 — GNU and Unix Commands
├── 104.x-*.md          # Topic 104 — Devices, Filesystems, FHS
├── 105.x-*.md          # Topic 105 — Shells and Shell Scripting
├── 106.x-*.md          # Topic 106 — User Interfaces and Desktops
├── 107.x-*.md          # Topic 107 — Administrative Tasks
├── 108.x-*.md          # Topic 108 — Essential System Services
├── 109.x-*.md          # Topic 109 — Networking Fundamentals
├── 110.x-*.md          # Topic 110 — Security
├── LPIC-1-Complete-Book.pdf    # نسخه کامل کتاب برای چاپ/مطالعه آفلاین
├── LPIC-1-Complete-Book.epub   # نسخه کامل کتاب برای ای‌ریدرها
└── LPIC-101-Roadmap.md          # نقشه راه و وضعیت پیشرفت مطالعه
```

---

## 📖 فهرست کامل مباحث

<details>
<summary><b>Exam 101-500 (کلیک کن برای باز شدن)</b></summary>

**Topic 101 — System Architecture**
- 101.1 تشخیص و پیکربندی سخت‌افزار
- 101.2 بوت شدن سیستم
- 101.3 تغییر Runlevel/Boot Target

**Topic 102 — Linux Installation and Package Management**
- 102.1 طراحی چیدمان دیسک
- 102.2 نصب Boot Manager
- 102.3 مدیریت کتابخانه‌های اشتراکی
- 102.4 مدیریت پکیج با Debian
- 102.5 مدیریت پکیج با RPM/YUM
- 102.6 لینوکس به‌عنوان مهمان مجازی‌سازی

**Topic 103 — GNU and Unix Commands**
- 103.1 کار با خط فرمان
- 103.2 پردازش متن با فیلترها
- 103.3 مدیریت پایه فایل‌ها
- 103.4 استریم‌ها، پایپ‌ها و ریدایرکت‌ها
- 103.5 مدیریت Process ها
- 103.6 اولویت اجرای Process ها
- 103.7 Regular Expressions
- 103.8 ویرایش پایه با vi

**Topic 104 — Devices, Linux Filesystems, FHS**
- 104.1 ساخت پارتیشن و فایل‌سیستم
- 104.2 یکپارچگی فایل‌سیستم
- 104.3 Mount/Unmount
- 104.5 دسترسی و مالکیت فایل
- 104.6 لینک‌های Hard/Symbolic
- 104.7 FHS و پیدا کردن فایل‌های سیستمی

</details>

<details>
<summary><b>Exam 102-500 (کلیک کن برای باز شدن)</b></summary>

**Topic 105 — Shells and Shell Scripting**
- 105.1 شخصی‌سازی محیط Shell
- 105.2 نوشتن اسکریپت‌های ساده

**Topic 106 — User Interfaces and Desktops**
- 106.1 نصب و تنظیم X11
- 106.2 دسکتاپ‌های گرافیکی
- 106.3 دسترسی‌پذیری

**Topic 107 — Administrative Tasks**
- 107.1 مدیریت کاربران و گروه‌ها
- 107.2 زمان‌بندی کارها (cron/at)
- 107.3 بومی‌سازی

**Topic 108 — Essential System Services**
- 108.1 مدیریت زمان سیستم
- 108.2 لاگ‌گیری سیستم
- 108.3 مبانی Mail Transfer Agent
- 108.4 مدیریت چاپگرها

**Topic 109 — Networking Fundamentals**
- 109.1 مبانی پروتکل‌های اینترنت
- 109.2 تنظیمات دائمی شبکه
- 109.3 عیب‌یابی شبکه
- 109.4 تنظیم DNS سمت کلاینت

**Topic 110 — Security**
- 110.1 وظایف مدیریت امنیتی
- 110.2 امنیت پایه هاست
- 110.3 رمزنگاری (SSH/GPG)

</details>

---

## 🚀 نحوه استفاده

### با Obsidian (روش پیشنهادی)
1. این ریپازیتوری را Clone کن:
   ```bash
   git clone https://github.com/USERNAME/REPO-NAME.git
   ```
2. پوشه را در Obsidian به‌عنوان Vault باز کن (**Open folder as vault**)
3. برای همگام‌سازی خودکار تغییرات آینده، از پلاگین **Obsidian Git** استفاده کن

### مطالعه مستقیم
- فایل `LPIC-1-Complete-Book.pdf` را با هر PDF Reader باز کن
- فایل `LPIC-1-Complete-Book.epub` را با Calibre، Apple Books، یا هر EPUB Reader دیگر باز کن

---

## 🛠️ ابزارها و منابع مکمل

- **منبع اصلی الهام‌بخش:** [دوره LPIC جادی](https://jadi.net)
- **مرجع رسمی سرفصل:** [LPI Exam 101/102 Objectives](https://www.lpi.org/our-certifications/exam-101-102-objectives)
- **ابزار مدیریت یادداشت:** [Obsidian](https://obsidian.md) + [Obsidian Git](https://github.com/Vinzent03/obsidian-git)

---

## 📌 وضعیت پروژه

- [x] Exam 101-500 — تکمیل شده (۲۳/۲۳ زیرمبحث)
- [x] Exam 102-500 — تکمیل شده (۱۹/۱۹ زیرمبحث)
- [ ] بازبینی نهایی و رفع اشکالات احتمالی
- [ ] افزودن تست‌های خودآزمایی (Quiz) برای هر Topic

جزئیات کامل پیشرفت در فایل [`LPIC-101-Roadmap.md`](./LPIC-101-Roadmap.md) موجود است.

---

## ⚠️ سلب مسئولیت

این مجموعه یک منبع مطالعاتی شخصی و غیررسمی است و به هیچ‌وجه جایگزین منابع رسمی LPI نیست. دستورات مربوط به عملیات حساس (پارتیشن‌بندی، `dd`, `rm -rf`, فایروال و...) با هشدار مشخص شده‌اند، اما **همیشه قبل از اجرا روی سیستم واقعی، از داده‌های خود بک‌آپ بگیرید.**

---

## 📄 لایسنس

این محتوا برای استفاده‌ی شخصی و آموزشی آزاد است. در صورت استفاده یا بازنشر، ذکر منبع سپاسگزار خواهد بود.

---

<p align="center">ساخته‌شده با ❤️ در مسیر یادگیری Linux و Cyber Security</p>
