# AMZ AI ChatBot

A lightweight desktop AI chatbot built with **Python** and **Flet**. It connects to an OpenAI-compatible chat completions API and lets you send messages and view AI responses in a simple desktop interface.

**یک چت‌بات هوش مصنوعی دسکتاپ و سبک** که با **Python** و **Flet** ساخته شده است. این برنامه از طریق یک API سازگار با OpenAI به مدل هوش مصنوعی متصل می‌شود.

---

## Screenshots | تصاویر برنامه

| English UI | رابط فارسی |
|:---:|:---:|
| <img src="./assets/chatbot-english.png" alt="AMZ AI ChatBot English interface" width="100%"> | <img src="./assets/chatbot-persian.webp" alt="رابط فارسی AMZ AI ChatBot" width="100%"> |

---

## Features | امکانات

- Desktop interface built with Flet
- Chat completions through an OpenAI-compatible API
- Configurable model and API endpoint
- Custom system instruction for the assistant
- Message timestamps and a `Thinking...` status

- رابط دسکتاپ ساخته‌شده با Flet
- ارتباط با مدل هوش مصنوعی از طریق API سازگار با OpenAI
- امکان تنظیم مدل و آدرس API
- دستورالعمل اختصاصی برای شناخت و رفتار ربات
- نمایش زمان پیام‌ها و وضعیت `Thinking...`

## Project Structure | ساختار پروژه

```text
AMZ-AI-Chatbot/
├── main.py
├── config.py
├── requirements.txt
├── LICENSE
└── assets/
    ├── chatbot-english.png
    └── chatbot-persian.webp
```

## Requirements | پیش‌نیازها

- Python 3.10+
- Flet 0.28.3
- Requests

Install all required packages from the project directory | نصب تمام وابستگی‌ها از پوشه پروژه:

```bash
python -m pip install -r requirements.txt
```

The `requirements.txt` file pins Flet to version `0.28.3` and installs the `requests` library. | فایل `requirements.txt` نسخه Flet را روی `0.28.3` ثابت می‌کند و کتابخانه `requests` را نصب می‌کند.

## API Configuration | تنظیمات API

**You must provide your own API key to use this application.** This repository does not include a shared API key.

**برای استفاده از برنامه باید کلید API شخصی خودتان را وارد کنید.** هیچ کلید API مشترکی در این مخزن قرار داده نشده است.

1. Get an API key from your API provider.
2. Open `config.py`.
3. Find the `API_KEY` setting near the top of the file.
4. Replace its value with your own key:

1. از سرویس‌دهنده API خود یک کلید دریافت کنید.
2. فایل `config.py` را باز کنید.
3. مقدار متغیر `API_KEY` را در ابتدای فایل پیدا کنید.
4. مقدار آن را با کلید خودتان جایگزین کنید:

```python
API_KEY = "YOUR_API_KEY"
```

The API endpoint and model are configured in the same file:

آدرس API و نام مدل نیز در همین فایل تنظیم شده‌اند:

```python
API_URL = "https://api.xkiro.com/v1/chat/completions"
MODEL = "qwen/qwen3.8-omni-flash:free"
```

You normally only need to change `API_KEY`. Update `API_URL` or `MODEL` only if your provider requires different values.

معمولاً فقط لازم است `API_KEY` را تغییر دهید. اگر سرویس‌دهنده شما آدرس یا مدل متفاوتی ارائه می‌کند، مقادیر `API_URL` یا `MODEL` را هم به‌روزرسانی کنید.

> **Security | امنیت:** Never publish your real API key, commit it to GitHub, or include it in screenshots. Keep it private. If you accidentally publish a key, revoke it with your provider and create a new one.
>
> **کلید واقعی API را در GitHub منتشر نکنید** و آن را در تصاویر یا اسکرین‌شات‌ها قرار ندهید. اگر کلیدتان به‌اشتباه منتشر شد، آن را از پنل سرویس‌دهنده باطل کنید و کلید جدید بسازید.

## Run | اجرا

After configuring your API key, run:

پس از تنظیم کلید API، برنامه را اجرا کنید:

```bash
python main.py
```

## Built With | ساخته‌شده با

- Python
- Flet
- Requests
- OpenAI-compatible Chat Completions API

## License | مجوز استفاده

This project is licensed under the [MIT License](LICENSE). You may use, modify, and distribute it under the terms of that license, while retaining the copyright and license notice.

این پروژه تحت مجوز [MIT](LICENSE) منتشر شده است. استفاده، تغییر و بازنشر آن با رعایت شرایط مجوز و حفظ اطلاعیه کپی‌رایت و متن لایسنس مجاز است.

---

Created by **AMZ (CodeWithAMZ)**.
ساخته‌شده توسط **AMZ (CodeWithAMZ)**.
