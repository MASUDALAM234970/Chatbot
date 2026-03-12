# 🤖 AI Chatbot — Django + Flutter

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-4.x-green?style=for-the-badge&logo=django)
![Flutter](https://img.shields.io/badge/Flutter-3.x-blue?style=for-the-badge&logo=flutter)
![GetX](https://img.shields.io/badge/GetX-State_Management-purple?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Qwen2.5_1.5B-orange?style=for-the-badge)

**A Full-Stack AI Chatbot — Django REST API Backend + Flutter Mobile Frontend**

</div>

---

## 📋 Overview

This project is a fully functional AI Chatbot powered by the **Qwen 2.5-1.5B** language model.
It uses **Django REST Framework** as the backend API and **Flutter + GetX** as the mobile frontend.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🧠 AI Model | Qwen 2.5-1.5B-Instruct (Local) |
| 🌐 REST API | Django REST Framework |
| 📱 Mobile App | Flutter (Android & iOS) |
| ⚡ State Management | GetX |
| 💬 Chat History | Multi-turn conversation support |
| 🔄 Real-time Response | Streaming support |
| 🌙 Dark Theme | Clean and modern dark UI |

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
| Technology | Version | Purpose |
|-----------|---------|---------|
| Python | 3.11 | Programming Language |
| Django | 4.x | Web Framework |
| Django REST Framework | 3.x | API Framework |
| Transformers | latest | AI Model Library |
| PyTorch | latest | Deep Learning Engine |
| Qwen 2.5-1.5B | Instruct | AI Language Model |

### Frontend
| Technology | Version | Purpose |
|-----------|---------|---------|
| Flutter | 3.x | Mobile Framework |
| Dart | 3.x | Programming Language |
| GetX | 4.6.6 | State Management |
| HTTP | 1.2.1 | API Communication |

---

## 🚀 Installation & Setup

### ✅ Backend Setup (Django)

**1. Navigate to backend folder**
```bash
cd api_chatbot
```

**2. Create and activate Virtual Environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

**3. Install dependencies**
```bash
pip install django djangorestframework torch transformers
```

**4. Run migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

**5. Start the server**
```bash
# Local only
python manage.py runserver

# Network access (for mobile device)
python manage.py runserver 0.0.0.0:8000
```

---

### ✅ Frontend Setup (Flutter)

**1. Navigate to Flutter folder**
```bash
cd chatbot_app
```

**2. Install dependencies**
```bash
flutter pub get
```

**3. Set your PC IP Address**

Open `lib/app/services/api_service.dart`:
```dart
// Replace with your actual PC IP
static const String baseUrl = 'http://192.168.X.XXX:8000/api';
```

> 💡 To find your IP: open CMD → type `ipconfig` → look for IPv4 Address

**4. Run the app**
```bash
flutter run
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health/` | Check server status |
| `POST` | `/api/chat/` | Send message, get AI reply |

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

## 📱 App UI Preview

```
┌─────────────────────┐
│  🤖 AI Chatbot      │  ← AppBar
│  ● Online           │
├─────────────────────┤
│                     │
│    ┌─────────────┐  │
│    │ What is AI? │  │  ← User Message (Right)
│    └─────────────┘  │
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
│ [Type a message...] ➤│  ← Input Box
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

ALLOWED_HOSTS = ['*']   # Use specific IPs in production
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

| Problem | Solution |
|---------|----------|
| `ImportError: generate_reply` | Check that `generate_reply` function exists in `ml_model.py` |
| `Server connect failed` | Use `runserver 0.0.0.0:8000` and set `ALLOWED_HOSTS=['*']` |
| URL not found | Make sure `include('chatbot.urls')` is in `chatbot_project/urls.py` |
| Android HTTP blocked | Create `network_security_config.xml` with your IP |
| Model not loading | Check your internet connection for first-time download |

---

## 🔮 Future Plans

- [ ] 🔐 JWT Token Authentication
- [ ] 🗄️ Save Chat History to Database
- [ ] ☁️ Deploy on Railway / Render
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

**⭐ If you found this helpful, give it a Star!**

Made with ❤️ in Bangladesh 🇧🇩

</div>
