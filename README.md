# PublisherBot — Complete Multi-Account Telegram Publishing Suite

> A professional bot that manages multiple Telegram accounts: discovers groups, validates them, joins them, and publishes content automatically — with a full control panel inside Telegram and smart protection for your accounts.

**This repository is a showcase only — it contains no source code.**
The full source code is available for sale at **$40** — contact details below.

---

## Overview

PublisherBot manages the entire publishing cycle from start to finish:

1. **Discovery** — collect suitable groups from your accounts.
2. **Validation** — verify each group's status and posting rules.
3. **Joining** — add accounts to groups with safe daily limits.
4. **Publishing** — send messages with smart scheduling and spacing.
5. **Protection** — detect and handle issues automatically before they affect your accounts.
6. **Monitoring** — logs, statistics, and a full control panel from Telegram.

---

## Key Features

### 1) Multi-account management
- Run multiple Telegram accounts simultaneously, each with an independent session and a dedicated lock to prevent conflicts.
- Flexible roles per account (publisher / joiner / checker) with enable/disable control.
- Per-account daily limits, fully configurable.
- Official account health check via **@SpamBot** (good / limited / banned).

### 2) Full control panel inside Telegram
- Start and stop publishing, joining, and discovery from your phone.
- Manage accounts, messages, settings, and decisions.
- Live statistics: messages sent, successes, failures — per account.
- Instant notifications for decisions that need your input.

### 3) Automated discovery & validation
- Automatically collect groups from your accounts' folders.
- Inspect each group: validity, allowed posting type, media permissions, member count.
- Classify groups as: valid / pending / rejected — with a clear reason for each.

### 4) Smart joining
- Automatic joining with safe, configurable daily limits.
- Automatic handling of **FloodWait**, pending join requests, and retries.
- Respects Telegram's 500-group limit per account with smart load balancing.

### 5) Automated publishing
- Natural, human-like spacing between posts in groups.
- Hourly/daily caps per account + peak and rest windows.
- Multiple messages with spintext rotation and image/video support.
- Multiple message variants to avoid repetition.

### 6) Smart account protection
- **Success-rate gate:** automatically excludes any (account × group) pair whose success rate drops below 80%.
- **Throttle detection:** distinguishes account-level failure from group-level failure by analyzing error distribution.
- **Automatic blocking:** stops failing pairs before they waste attempts.
- Handles common errors: `BAD_REQUEST` · `FloodWait` · `FORBIDDEN` · payment-required groups.

### 7) Trust & decisions engine
- Per-membership states: accepted / suspected / rejected.
- Detects **permission loss** (`perm_lost`) and **group removed from folder** (`folder_removed`).
- Notifies the owner with a simple decision (keep / remove) via the Telegram bot.

### 8) Continuity & auto-resume
- Automatic resume of publishing after restarts or network drops.
- Automatic account reconnection when they come back online.
- Watchdog that restarts the bot after any unexpected stop.
- Periodic database backups.
- Clear separation between a manual stop (persists) and an unexpected exit (auto-resumes).

### 9) Tools & monitoring
- Detailed logs for every operation (publishing, joining, validation, discovery).
- Per-account, per-hour statistics.
- Helper tools: dead-group cleanup, leave-dead, member export, rate measurement, permission checks.

---

## Engineering Solutions Applied

- **Separating account failure from group failure** by analyzing failure distribution.
- **Per-account session locking** to prevent conflicts between operations.
- **Complete state in SQLite** with a shared work journal between agents.
- **Configurable success gates** for every (account × group) pair.
- **Smart resume** that persists publishing state and restores it after any interruption.
- **Isolated secrets** (sessions, settings, databases) kept outside the repository.

---

## Tech Stack

`Python` · `Telethon` · `SQLite` · `Telegram Bot API` · `Windows Task Scheduler`

---

## Purchase & Contact

**Full source code for sale: $40.**

- **Telegram:** [@noryx_dev](https://t.me/noryx_dev)
- **Instagram:** [instagram.com/noryx_dev](https://www.instagram.com/noryx_dev)

---

# PublisherBot — نظام نشر وترويج تلقائي متكامل على تيليجرام

> بوت احترافي لإدارة عدة حسابات تيليجرام، يكتشف الجروبات، يفحصها، ينضم إليها، وينشر فيها المحتوى تلقائياً — مع لوحة تحكم كاملة من داخل تيليجرام وحماية ذكية للحسابات.

**هذا المستودع للعرض والتعريف فقط — لا يحتوي على الكود المصدري.**
الكود الكامل متوفر للبيع بسعر **40 دولاراً** — تفاصيل التواصل في الأسفل.

---

## نظرة عامة

PublisherBot نظام متكامل يدير دورة النشر كاملة من أولها إلى آخرها:

1. **الاكتشاف** — جمع الجروبات المناسبة من حساباتك.
2. **الفحص** — التحقق من صلاحية كل جروب وقبوله للنشر.
3. **الانضمام** — دخول الحسابات للجروبات بحدود آمنة.
4. **النشر** — إرسال الرسائل بجدولة وتباعد ذكي.
5. **الحماية** — كشف المشاكل ومعالجتها تلقائياً قبل أن تؤثر على حساباتك.
6. **المراقبة** — سجلات وإحصائيات ولوحة تحكم كاملة من تيليجرام.

---

## الميزات الرئيسية

### 1) إدارة حسابات متعددة
- تشغيل عدة حسابات تيليجرام في الوقت نفسه، كل حساب بجلسة مستقلة وقفل خاص يمنع التعارض.
- أدوار مرنة لكل حساب (نشر / انضمام / فحص) مع إمكانية التعطيل والتفعيل.
- حدود يومية قابلة للضبط لكل حساب على حدة.
- فحص صحة الحساب الرسمي عبر **@SpamBot** (سليم / مقيّد / محظور).

### 2) لوحة تحكم كاملة عبر بوت تيليجرام
- تشغيل وإيقاف النشر والانضمام والاكتشاف من هاتفك.
- إدارة الحسابات، الرسائل، الإعدادات، والقرارات.
- إحصائيات حيّة: عدد الرسائل، النجاح، الفشل، لكل حساب.
- إشعارات فورية بالقرارات التي تحتاج رأيك.

### 3) الاكتشاف والفحص الآلي
- جمع الجروبات تلقائياً من مجلدات الحسابات.
- فحص كل جروب: الصلاحية، نوع النشر المسموح، الوسائط، عدد الأعضاء.
- تصنيف الجروبات إلى: صالح / معلّق / مرفوض — مع سبب واضح لكل تصنيف.

### 4) الانضمام الذكي
- انضمام تلقائي بحدود يومية آمنة قابلة للضبط.
- معالجة **FloodWait** وطلبات الانضمام المعلّقة وإعادة المحاولة تلقائياً.
- احترام سقف تيليجرام (500 مجموعة لكل حساب) مع توزيع ذكي بين الحسابات.

### 5) النشر التلقائي
- نشر في الجروبات بتباعد طبيعي يشبه السلوك البشري.
- سقف ساعة/يوم لكل حساب + نوافذ ذروة وراحة.
- رسائل متعددة مع تدوير الصياغة (Spintext) ودعم الصور والفيديو.
- نسخ متعددة لكل رسالة لتجنّب التكرار.

### 6) الحماية الذكية للحسابات
- **بوابة معدل النجاح:** استبعاد تلقائي لأي (حساب × جروب) تنخفض نسبة نجاحه عن 80%.
- **كشف الخنق:** تمييز فشل الحساب عن فشل الجروب عبر تحليل توزيع الأخطاء.
- **حجب تلقائي:** إيقاف الأزواج الفاشلة قبل أن تستهلك المحاولات.
- معالجة الأخطاء الشائعة: `BAD_REQUEST` · `FloodWait` · `FORBIDDEN` · طلبات الدفع.

### 7) نظام الثقة والقرارات
- حالات لكل عضوية: مقبول / مشتبه / مرفوض.
- كشف **فقدان الصلاحية** (`perm_lost`) و**إزالة الجروب من المجلد** (`folder_removed`).
- إشعار المالك بقرار بسيط (أبقِ / أزل) عبر بوت تيليجرام.

### 8) الاستمرارية والاستئناف
- استئناف تلقائي للنشر بعد إعادة التشغيل أو انقطاع الشبكة.
- إعادة اتصال الحسابات تلقائياً عند عودتها.
- حارس (Watchdog) يعيد تشغيل البوت عند أي توقف غير متوقع.
- نسخ احتياطي دوري لقاعدة البيانات.
- فصل واضح بين «الإيقاف اليدوي» (يبقى) و«الخروج غير المتوقع» (يُستأنف).

### 9) أدوات ومراقبة
- سجلات مفصّلة لكل عملية (نشر، انضمام، فحص، اكتشاف).
- إحصائيات لكل حساب وكل ساعة.
- أدوات مساعدة: تنظيف الجروبات الميتة، مغادرة الميتة، تصدير الأعضاء، قياس المعدلات، فحص الصلاحيات.

---

## الحلول الهندسية المطبقة

- **فصل فشل الحساب عن فشل الجروب** عبر تحليل توزيع الإخفاقات.
- **قفل جلسة لكل حساب** لمنع التعارض بين العمليات.
- **حالة كاملة في SQLite** مع سجل عمل مشترك بين الوكلاء.
- **بوابات نجاح قابلة للضبط** لكل زوج (حساب × جروب).
- **استئناف ذكي** يحفظ حالة النشر ويستأنفها بعد أي انقطاع.
- **أسرار معزولة** (جلسات، إعدادات، قواعد بيانات) خارج المستودع.

---

## التقنيات المستخدمة

`Python` · `Telethon` · `SQLite` · `Telegram Bot API` · `Windows Task Scheduler`

---

## الشراء والتواصل

**الكود الكامل للبيع بسعر 40 دولاراً.**

- **تيليجرام:** [@noryx_dev](https://t.me/noryx_dev)
- **إنستغرام:** [instagram.com/noryx_dev](https://www.instagram.com/noryx_dev)

*هذا المستودع للعرض فقط — لا يحتوي على الكود المصدري.*
