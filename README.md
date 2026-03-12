# 🤖 AI Chatbot — Django + Flutter

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-4.x-green?style=for-the-badge&logo=django)
![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?style=for-the-badge&logo=flutter)
![GetX](https://img.shields.io/badge/GetX-State_Management-purple?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Qwen2.5_1.5B-orange?style=for-the-badge)

**একটি পূর্ণাঙ্গ AI Chatbot — Django REST API Backend + Flutter Mobile Frontend**

</div>

---

## 📋 সংক্ষিপ্ত বিবরণ

এই প্রজেক্টে **Qwen 2.5-1.5B** AI মডেল ব্যবহার করে একটি সম্পূর্ণ Chatbot তৈরি করা হয়েছে।
Backend হিসেবে **Django REST Framework** এবং Mobile Frontend হিসেবে **Flutter + GetX** ব্যবহার করা হয়েছে।

---

## ✨ Features

| Feature | বিবরণ |
|---------|--------|
| 🧠 AI Model | Qwen 2.5-1.5B-Instruct (Local) |
| 🌐 REST API | Django REST Framework |
| 📱 Mobile App | Flutter (Android & iOS) |
| ⚡ State Management | GetX |
| 💬 Chat History | Multi-turn conversation |
| 🔄 Real-time Response | Streaming support |
| 🌙 Dark Theme | Beautiful dark UI |

---

## 🗂️ Project Structure

```
📦 Root
├── 🐍 api_chatbot/                  ← Django Backend
│   ├── chatbot_project/
│   │   ├── settings.py              ← Django Configuration
│   │   ├── urls.py                  ← Main URL Router
│   │   └── wsgi.py
│   ├── chatbot/
│   │   ├── ml_model.py              ← AI Model Logic
│   │   ├── views.py                 ← API Endpoints
│   │   ├── urls.py                  ← App URL Patterns
│   │   └── __init__.py
│   ├── manage.py
│   └── requirements.txt
│
└── 📱 chatbot_app/                  ← Flutter Frontend
    └── lib/
        ├── main.dart                ← App Entry Point
        └── app/
            ├── bindings/
            │   └── chat_binding.dart     ← GetX Binding
            ├── controllers/
            │   └── chat_controller.dart  ← Business Logic
            ├── models/
            │   └── message_model.dart    ← Data Model
            ├── services/
            │   └── api_service.dart      ← HTTP Calls
            └── views/
                └── chat_view.dart        ← UI Screen
```

---

## 🛠️ Tech Stack

### Backend
| Technology | Version | কাজ |
|-----------|---------|-----|
| Python | 3.11 | Programming Language |
| Django | 4.x | Web Framework |
| Django REST Framework | 3.x | API Framework |
| Transformers | latest | AI Model Library |
| PyTorch | latest | Deep Learning |
| Qwen 2.5-1.5B | Instruct | AI Language Model |

### Frontend
| Technology | Version | কাজ |
|-----------|---------|-----|
| Flutter | 3.x | Mobile Framework |
| Dart | 3.x | Programming Language |
| GetX | 4.6.6 | State Management |
| HTTP | 1.2.1 | API Communication |

---

## 🚀 Installation & Setup

### ✅ Backend Setup (Django)

**1. Clone করো এবং folder এ যাও**
```bash
cd api_chatbot
```

**2. Virtual Environment বানাও**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

**3. Dependencies Install করো**
```bash
pip install django djangorestframework torch transformers
```

**4. Migrations চালাও**
```bash
python manage.py makemigrations
python manage.py migrate
```

**5. Server চালাও**
```bash
# Local
python manage.py runserver

# Network (Phone থেকে access এর জন্য)
python manage.py runserver 0.0.0.0:8000
```

---

### ✅ Frontend Setup (Flutter)

**1. Flutter folder এ যাও**
```bash
cd chatbot_app
```

**2. Dependencies Install করো**
```bash
flutter pub get
```

**3. IP Address ঠিক করো**

`lib/app/services/api_service.dart` খোলো:
```dart
// তোমার PC এর IP দাও
static const String baseUrl = 'http://192.168.X.XXX:8000/api';
```

> 💡 PC এর IP জানতে: CMD তে `ipconfig` দাও → IPv4 Address দেখো

**4. App চালাও**
```bash
flutter run
```

---

## 📡 API Endpoints

| Method | Endpoint | বিবরণ |
|--------|----------|--------|
| `GET` | `/api/health/` | Server status check |
| `POST` | `/api/chat/` | Message পাঠাও, reply নাও |

### Request Example
```json
POST /api/chat/
{
  "message": "What is Python?",
  "history": [
    {"role": "user", "content": "Hello"},
    {"role": "assistant", "content": "Hi! How can I help?"}
  ]
}
```

### Response Example
```json
{
  "reply": "Python is a high-level, easy-to-learn programming language."
}
```

---

## 📱 App Screenshots

```
┌─────────────────────┐
│  🤖 AI Chatbot      │  ← AppBar
│  ● Online           │
├─────────────────────┤
│                     │
│  ┌───────────────┐  │
│  │ What is AI?   │  │  ← User Message (Right)
│  └───────────────┘  │
│                     │
│  ┌───────────────┐  │
│  │ AI is the     │  │  ← Bot Reply (Left)
│  │ simulation of │  │
│  │ human intel.. │  │
│  └───────────────┘  │
│                     │
│  Bot typing... ⏳   │  ← Loading Indicator
│                     │
├─────────────────────┤
│ [Message লেখো...] ➤│  ← Input Box
└─────────────────────┘
```

---

## ⚙️ Configuration

### Django `settings.py`
```python
INSTALLED_APPS = [
    ...
    'rest_framework',
    'chatbot',
]

ALLOWED_HOSTS = ['*']   # Production এ specific IP দাও
```

### Android HTTP Permission

`android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<application
    android:usesCleartextTraffic="true"
    android:networkSecurityConfig="@xml/network_security_config">
```

`android/app/src/main/res/xml/network_security_config.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">192.168.0.104</domain>
    </domain-config>
</network-security-config>
```

---

## 🔧 Troubleshooting

| সমস্যা | সমাধান |
|--------|--------|
| `ImportError: generate_reply` | `ml_model.py` তে function আছে কিনা দেখো |
| `Server connect হচ্ছে না` | `runserver 0.0.0.0:8000` দাও, `ALLOWED_HOSTS=['*']` দাও |
| URL not found | `chatbot_project/urls.py` তে `include('chatbot.urls')` আছে কিনা দেখো |
| Android HTTP Block | `network_security_config.xml` বানাও |
| Model load হচ্ছে না | Internet connection চেক করো |

---

## 🔮 Future Plans

- [ ] 🔐 JWT Authentication
- [ ] 🗄️ Database এ Chat History Save
- [ ] 🌐 Deploy on Railway/Render
- [ ] 🔊 Voice Input Support
- [ ] 🌍 Multi-language Support
- [ ] 📊 Chat Analytics Dashboard

---

## 👨‍💻 Developer

| | |
|---|---|
| **Name** | MD ALAM |
| **Project** | Django + Flutter AI Chatbot |
| **AI Model** | Qwen 2.5-1.5B-Instruct |
| **Location** | Dhaka, Bangladesh 🇧🇩 |

---

## 📄 License

```
MIT License — Free to use and modify
```

---

<div align="center">

**⭐ ভালো লাগলে Star দিতে ভুলো না!**

Made with ❤️ in Bangladesh 🇧🇩

</div>
