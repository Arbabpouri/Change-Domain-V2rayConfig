[English](README.md) · 🌐 **فارسی**

# ربات تلگرام تغییر دامین کانفیگ V2Ray

یک ربات تلگرام نوشته‌شده با کتابخانه Telethon که دامین‌های موجود در لینک‌های کانفیگ `vmess://` و `vless://` را بر اساس جفت‌دامین‌های تعریف‌شده در تنظیمات جایگزین کرده و وضعیت پینگ سرور را بررسی می‌کند.

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-Telegram%20Bot-26A5E4?logo=telegram&logoColor=white)

## امکانات

- **تغییر دامین کانفیگ VMess (`vmess://`)**: رمزگشایی Base64 کانفیگ، جستجوی فیلد `host` در جفت‌دامین‌های تنظیمات، جایگزینی با دامین متناظر و کدگذاری مجدد لینک.
- **تغییر دامین کانفیگ VLESS (`vless://`)**: استخراج پارامتر `host=` از لینک `vless://`، جایگزینی با دامین متناظر در `config/config.json` و ارسال لینک جدید.
- **بررسی پینگ سرور**: اندازه‌گیری میانگین زمان پاسخ (ms) با استفاده از `pythonping` و نمایش وضعیت `❗️ OFF` در صورت عدم دسترسی.
- **منوی تعاملی تلگرام**: کیبورد اختصاصی در چت خصوصی شامل دکمه‌های **دریافت سرور** (`💢 دریافت سرور 💢`)، **کنسل کردن** (`❌ کنسل کردن ❌`) و **پشتیبانی** (`👨‍💻 پشتیبانی 👨‍💻`).
- **ثبت لاگ**: ذخیره گزارش‌های اجرای ربات در فایل `log.txt`.

## تکنولوژی‌های استفاده‌شده

- **زبان برنامه‌نویسی**: Python 3
- **کلاینت تلگرام**: [Telethon](https://docs.telethon.dev/)
- **بررسی شبکه**: [pythonping](https://pypi.org/project/pythonping/)

## ساختار پروژه

```text
Change-Domain-V2rayConfig/
├── config/
│   └── config.json      # اطلاعات اتصال ربات، آیدی پشتیبان و لیست دامین‌ها
├── main.py              # کد اصلی ربات، پردازش کانفیگ‌ها و پینگ
├── README.md            # مستندات انگلیسی
└── README.fa.md         # مستندات فارسی
```

## راه‌اندازی و نصب

1. **کلون کردن مخزن**:
   ```bash
   git clone https://github.com/Arbabpouri/Change-Domain-V2rayConfig.git
   cd Change-Domain-V2rayConfig
   ```

2. **نصب پیش‌نیازها**:
   ```bash
   pip3 install telethon pythonping
   ```
   > **نکته:** در صورت نبود کتابخانه‌های `telethon` یا `pythonping` هنگام اجرا، فایل `main.py` تلاش می‌کند آن‌ها را به‌صورت خودکار با `pip3` نصب کند.

3. **پیکربندی ربات** از طریق ویرایش فایل `config/config.json` (بخش [تنظیمات](#تنظیمات) را ببینید).

## تنظیمات

پیش از اجرای ربات، مقادیر فایل `config/config.json` را تنظیم کنید:

| کلید | نوع | توضیحات |
| --- | --- | --- |
| `ApiID` | `integer` | شناسه API تلگرام دریافتی از [my.telegram.org](https://my.telegram.org) |
| `ApiHash` | `string` | هش API تلگرام دریافتی از [my.telegram.org](https://my.telegram.org) |
| `Token` | `string` | توکن ربات تلگرام دریافتی از `@BotFather` |
| `AdminUsername` | `string` | نام کاربری تلگرام (بدون `@`) برای لینک دکمه پشتیبانی |
| `server_start_with` | `array[string]` | لیست پیشوندهای کانفیگ تعریف‌شده در `config/config.json` |
| `hosts` | `array[[string, string]]` | جفت‌دامین‌هایی که در صورت تطابق `host` کانفیگ با یکی از آن‌ها، با دیگری جایگزین می‌شود |

نمونه `config/config.json`:

```json
{
    "ApiID": 123456,
    "ApiHash": "your_api_hash",
    "Token": "your_bot_token",
    "AdminUsername": "your_support_username",
    "server_start_with": ["vmess://"],
    "hosts": [
        ["old.example.com", "new.example.com"]
    ]
}
```

## نحوه استفاده

اجرای ربات:

```bash
python3 main.py
```

در چت خصوصی با ربات در تلگرام:

- `/start` — نمایش منوی اصلی ربات.
- **💢 دریافت سرور 💢** — ارسال لینک کانفیگ `vmess://` یا `vless://` برای دریافت نسخه به‌روزرسانی‌شده به همراه وضعیت پینگ.
- **❌ کنسل کردن ❌** — لغو حالت دریافت سرور و بازگشت به منوی اصلی.
- **👨‍💻 پشتیبانی 👨‍💻** — ارسال دکمه ارتباط مستقیم با `https://t.me/<AdminUsername>`.
