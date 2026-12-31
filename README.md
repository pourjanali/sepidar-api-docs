# Sepidar API 112 · مستندات وب‌سرویس سپیدار

[**Swagger UI**](https://pourjanali.github.io/sepidar-api-docs/) · [**OpenAPI JSON**](https://pourjanali.github.io/sepidar-api-docs/sepidar-api.json) · [فارسی](#fa) · [English](#en) · [Examples / نمونه‌ها](#examples) · [SDKs & tools](#tools)

| API version | OpenAPI | Operations | Tags | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 112 | 3.0.3 | 222 | 37 | 125 | 76 | 7 | 14 |

<a id="fa"></a>
<div dir="rtl">

## راهنمای فارسی

این مخزن یک نسخهٔ غیررسمی از مستندات وب‌سرویس سپیدار است. برای بررسی مسیرها، پارامترها و ساختار پاسخ‌ها از [Swagger UI](https://pourjanali.github.io/sepidar-api-docs/) استفاده کنید. برای وارد کردن مشخصات در ابزارهای توسعه، [فایل JSON](sepidar-api.json) را دریافت کنید. آمار بالا تعداد عملیات تعریف‌شده در همین فایل را نشان می‌دهد.

### اولین درخواست

۱. در Swagger گروه **General** را باز کنید و `GET /General/GenerationVersion` را ببینید. این عملیات برای بررسی نسخهٔ وب‌سرویس است.

۲. درخواست را با [نمونهٔ پایین](#examples) روی سرور خود اجرا کنید. آدرس پیش‌فرض سند `http://localhost:7373/api` است. اگر سپیدار روی سرور دیگری اجرا می‌شود، آدرس پایه را تغییر دهید. GitHub Pages فقط مستندات را میزبانی می‌کند.

۳. در پاسخ موفق، مقدار `GenerationVersion` را بررسی کنید. پاسخ ممکن است شامل شمارهٔ قفل (`LockNumber`) هم باشد. پیش از اشتراک‌گذاری پاسخ، این مقدار را حذف کنید.

### ورود فروشگاه اینترنتی با کد اتصال

در سپیدار ویندوزی ۶.۳.۰، از مسیر **شرکت ← عملیات ← توکن دسترسی به وب‌سرویس** توکن اختصاصی ایجاد کنید. شناسهٔ یکتای آن را به‌عنوان `ConnectionCode` بفرستید. ورود با این روش به ثبت دستگاه نیاز ندارد. روش قبلی با `POST /Devices/Register` و `POST /Users/Login` همچنان در سند موجود است.

- **ورود** — در پاسخ `ECommerceLogin` دو مقدار `AccessToken` و `RefreshToken` دریافت می‌کنید. برای درخواست‌های محافظت‌شده، توکن دسترسی را در هدر `Authorization` بفرستید.
- **تمدید** — آخرین `RefreshToken` را به `ECommerceRefresh` بدهید. پس از دریافت و بررسی هر دو توکن جدید، آن‌ها را با هم جایگزین کنید.
- **لغو** — آخرین `RefreshToken` را به `ECommerceRevoke` بفرستید. پس از تأیید موفقیت، اطلاعات نشست را از برنامه پاک کنید.

برای هر اتصال فروشگاه، توکن‌ها را جداگانه نگه دارید. کد اتصال و توکن‌ها را در مخزن، لاگ یا تصویر صفحه منتشر نکنید. برای اتصال راه دور از HTTPS استفاده کنید.

### کدام نسخه را در هدر بفرستیم؟

عدد **۱۱۲** نسخهٔ سند است. مقدار هدر `GenerationVersion` را از بخش **Parameters** همان عملیات بخوانید. برای نمونه، در تعریف `GET /Items` مقدار این هدر **۱۰۱** است. همین تعریف علاوه بر Bearer، سه هدر `IntegrationID`، `ArbitraryCode` و `EncArbitraryCode` را هم الزامی اعلام می‌کند.

سه عملیات ورود، تمدید و لغو در سند چنین هدرهایی ندارند. اگر دریافت کالا پس از ورود موفق خطا داد، نیازمندی‌های مسیر و رفتار نسخهٔ نصب‌شده را بررسی کنید. کافی بودن Bearer به‌تنهایی برای دریافت کالا در این مخزن روی سرور واقعی تأیید نشده است.

</div>

<a id="en"></a>

## English guide

This unofficial mirror publishes Sepidar's API specification through GitHub Pages. Browse operations, parameters and responses in [Swagger UI](https://pourjanali.github.io/sepidar-api-docs/) or import the [JSON specification](sepidar-api.json) into your development tools. The table above counts operations in the checked-in file.

### First request

1. Open **General** in Swagger UI and inspect `GET /General/GenerationVersion`.
2. Run the [version check](#examples) against your Sepidar service. The specification defaults to `http://localhost:7373/api`. Replace it with your installation's API root. GitHub Pages serves the documentation only.
3. Read `GenerationVersion` from the response. Redact the optional `LockNumber` before sharing diagnostic output.

### ECommerce authentication

In Sepidar for Windows 6.3.0, create a web service access token under **Company → Operations → Web service access token**. Pass its unique identifier as `ConnectionCode`. This login flow requires no device registration. The specification also retains the legacy `POST /Devices/Register` and `POST /Users/Login` flow.

- **Login** — Read `AccessToken` and `RefreshToken` from the `ECommerceLogin` response. Send the access token in the `Authorization` header for protected operations.
- **Refresh** — Send the current `RefreshToken` to `ECommerceRefresh`. Validate both returned tokens before replacing the stored pair together.
- **Revoke** — Send the latest `RefreshToken` to `ECommerceRevoke`. Clear local session data once the service confirms success.

Keep credentials separate for each store connection. Keep connection codes and tokens out of source control, logs and screenshots. Use HTTPS for remote connections.

### Selecting the generation version

**112** is the document version. Check **Parameters** on each operation for its `GenerationVersion` header. For example, the schema for `GET /Items` specifies **101** and requires `IntegrationID`, `ArbitraryCode` and `EncArbitraryCode` alongside Bearer authentication.

The three ECommerce authentication operations declare no such headers. If login succeeds but an Items request fails, check the operation requirements against the installed service. Bearer-only access to Items has not been verified against a live server here.

<a id="examples"></a>

## Request examples · نمونه درخواست‌ها

### Check the service version · بررسی نسخهٔ سرویس

```sh
curl -i -H "Accept: application/json" "http://localhost:7373/api/General/GenerationVersion"
```

### ECommerce · ورود، تمدید و لغو

**Base URL** `http://localhost:7373/api` · **Content-Type** `application/json` · **Success** `201 Created`

| Method | Path | JSON request body · بدنهٔ درخواست | Response fields · فیلدهای پاسخ |
| --- | --- | --- | --- |
| POST | `/Users/ECommerceLogin` | `{"ConnectionCode":"<connection-code>"}` | `AccessToken`, `RefreshToken`, `UserID`, `Title` |
| POST | `/Users/ECommerceRefresh` | `{"RefreshToken":"<current-refresh-token>"}` | `AccessToken`, `RefreshToken`, `UserID`, `Title` |
| POST | `/Users/ECommerceRevoke` | `{"RefreshToken":"<current-refresh-token>"}` | `StatusCode`, `Body`, `ResponseType`, `contentType`, `FileName` |

**Protected requests · درخواست‌های احرازشده**

```http
Authorization: Bearer <access-token>
```

### Run Swagger UI locally · اجرای محلی مستندات

```sh
git clone https://github.com/pourjanali/sepidar-api-docs.git
cd sepidar-api-docs
python -m http.server 8080 --bind 127.0.0.1
```

Open [http://127.0.0.1:8080/](http://127.0.0.1:8080/). [swagger-initializer.js](swagger-initializer.js) loads [sepidar-api.json](sepidar-api.json) from the same directory. Browser restrictions such as CORS may block **Try it out**. Use an HTTP client to check the service directly.

<div dir="rtl">

[صفحهٔ محلی مستندات](http://127.0.0.1:8080/) را باز کنید. برای این کار پایتون ۳ کافی است. اگر مرورگر به دلیل محدودیت‌هایی مانند CORS اجرای درخواست را مسدود کرد، سرویس را مستقیم با یک ابزار HTTP بررسی کنید.

</div>

<a id="tools"></a>

## SDKs & tools · ابزارهای مرتبط

| Project | Purpose · کاربرد |
| --- | --- |
| [Sepidar API Tester](https://github.com/pourjanali/SepidarAPITester) · [Windows x64 download](https://github.com/pourjanali/SepidarAPITester/releases/latest) | Desktop API testing · تست گرافیکی وب‌سرویس |
| [PHP SDK](https://github.com/pourjanali/sepidar-php-sdk) | PHP clients and examples · کلاینت‌ها و نمونه‌های PHP |
| [Laravel](https://github.com/pourjanali/sepidar-laravel) | Service classes · نمونه سرویس‌های لاراول |
| [Python SDK](https://github.com/pourjanali/sepidar-python-sdk) | Device registration and login · ثبت دستگاه و ورود با نام کاربری |

[Official Sepidar documentation · مستندات رسمی سپیدار](https://www.sepidarsystem.com/api/sepidar/) · [Report an issue · گزارش مشکل](https://github.com/pourjanali/sepidar-api-docs/issues) · [MIT License](LICENSE)

Maintained by [Behnam Pourjanali](https://github.com/pourjanali)
