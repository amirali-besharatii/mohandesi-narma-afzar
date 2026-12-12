# جلسهٔ ۴: اصول پایهٔ طراحی نرم‌افزار

## ۱. هدف طراحی
تقسیم سامانه به اجزای کوچک با مسئولیت روشن، وابستگی محدود و امکان آزمون مستقل. طراحی بر پایهٔ نیازمندی‌های FR-01 تا FR-09 جلسهٔ دوم انجام شده است.

## ۲. ماژول‌های پیشنهادی
| ماژول | مسئولیت | ورودی / خروجی |
|---|---|---|
| Sensor Gateway | دریافت و نرمال‌سازی پیام | پیام ورودی / داده استاندارد |
| Data Quality | بررسی قالب، تازگی و تکرار | داده / وضعیت کیفیت |
| Event Evaluator | ارزیابی قواعد نسخه‌دار و ساخت رخداد نرم‌افزاری | داده معتبر / رخداد |
| Alert Manager | چرخه عمر هشدار و اولویت | رخداد / هشدار |
| Notification | تحویل اعلان به کانال‌های مجاز | هشدار / نتیجه تحویل |
| Identity & Access | احراز هویت و مجوزها | درخواست / تصمیم دسترسی |
| Incident Workflow | ثبت بررسی و نتیجه اپراتور | اقدام کاربر / سابقه |
| Reporting & Audit | گزارش و سوابق ممیزی | داده رخداد / گزارش |

## ۳. نمودار وابستگی ماژول‌ها
```mermaid
flowchart TD
  Gateway[Sensor Gateway] --> Quality[Data Quality]
  Quality --> Evaluator[Event Evaluator]
  Evaluator --> Alert[Alert Manager]
  Alert --> Notify[Notification]
  Alert --> Workflow[Incident Workflow]
  Identity[Identity & Access] --> Workflow
  Identity --> Reporting[Reporting & Audit]
  Alert --> Reporting
  Workflow --> Reporting
  Quality --> Reporting
```

## ۴. Cohesion (انسجام)
انسجام یعنی میزان تمرکز عناصر یک ماژول بر یک مسئولیت مشخص.
- **انسجام بالا:** Data Quality فقط اعتبار و تازگی داده را بررسی می‌کند.
- **انسجام پایین:** یک ماژول هم‌زمان پیام حسگر را دریافت کند، رابط کاربری را بسازد، کاربر را احراز هویت کند و گزارش صادر کند.
- **تصمیم طراحی:** مسئولیت‌های دریافت، ارزیابی، هشدار و گزارش جدا شده‌اند تا تغییر یک بخش کمترین اثر را بر بقیه داشته باشد.

## ۵. Coupling (وابستگی)
وابستگی یعنی میزان شناخت و اتکای یک ماژول به جزئیات داخلی ماژول دیگر.
- **وابستگی زیاد:** Event Evaluator مستقیماً به جداول پایگاه داده و جزئیات پیام‌رسان اعلان وابسته باشد.
- **وابستگی کمتر:** ارتباط از طریق قراردادهای داده و interfaceهای پایدار انجام شود.
- **تصمیم طراحی:** ماژول‌ها فقط قراردادهای عمومی مانند Event، Alert و SensorReading را مصرف کنند؛ جزئیات ذخیره‌سازی پشت رابط repository پنهان بماند.

## ۶. قراردادهای دادهٔ مفهومی
| موجودیت | فیلدهای کلیدی |
|---|---|
| SensorReading | readingId, sensorId, zoneId, value, unit, observedAt, receivedAt, quality |
| Event | eventId, eventType, zoneId, createdAt, ruleVersion, evidenceRefs |
| Alert | alertId, eventId, priority, status, createdAt, acknowledgedBy |
| ReviewRecord | recordId, alertId, reviewerId, reviewedAt, outcome, note |
| AuditEntry | entryId, actorId, action, targetId, occurredAt |

مقادیر حسگر و واحدها باید با مشخصات معتبر دستگاه و محیط هدف تعریف شوند؛ این سند آستانهٔ عملیاتی تعیین نمی‌کند.

## ۷. اصول طراحی منتخب
1. **Single Responsibility:** هر ماژول یک دلیل اصلی برای تغییر داشته باشد.
2. **Separation of Concerns:** منطق ارزیابی از رابط کاربری جدا باشد.
3. **Dependency Inversion:** منطق اصلی به interface وابسته باشد نه فناوری ذخیره‌سازی.
4. **Fail visibly:** قطع ارتباط و دادهٔ نامعتبر آشکار و قابل گزارش باشند.
5. **Auditability:** تغییر وضعیت هشدار قابل ردیابی باشد.

## ۸. ریسک طراحی
اگر کیفیت داده نادیده گرفته شود، دادهٔ قدیمی ممکن است به‌اشتباه به‌عنوان وضعیت جاری نمایش داده شود. بنابراین وضعیت کیفیت و زمان دریافت بخشی اجباری از مدل داده است.
