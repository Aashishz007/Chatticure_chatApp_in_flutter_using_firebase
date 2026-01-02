# Chatticure_chatApp_in_flutter_using_firebase

**Chatticure_chatApp_in_flutter_using_firebase** is a real-time chat application built with **Flutter** and **Firebase**.  
This project demonstrates how to create a reliable, scalable messaging app using modern Flutter architecture and Firebase services.

## 🧭 Overview

Instant communication is a core feature of modern apps.

This project helps you learn:

- How Flutter connects with Firebase
- How real-time messaging works
- How authentication and data security fit together
- How to organize a production-ready Flutter project

Whether you’re practicing or extending it into your own product, this project is a great starting point.

## ✨ Features

- **🔐 User Authentication**
  Secure login / signup using Firebase Authentication.

- **⚡ Real-time Messaging**
  Messages appear instantly using Cloud Firestore.

- **🎨 Clean UI**
  Simple, intuitive chat interface built with reusable widgets.

- **🛡 Error Handling**
  Input validation and safe network handling.

- **📁 Scalable Architecture**
  Organized folders for screens, widgets, and services.

> Future enhancements you can add: push notifications, typing indicators, read receipts, media messages, and more.

## 📸 Screenshots

- **Home Screen**  
  ![Home Screen](assets/screenshots/home.png)

- **Login Screen**  
  ![Login Screen](assets/screenshots/login.png)

- **Signup Screen**  
  ![Signup Screen](assets/screenshots/signup.png)

- **Search Screen**  
  ![Search Screen](assets/screenshots/search.png)

- **Chat Screen**  
  ![Chat Screen](assets/screenshots/chatscreen.png)

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Aashishz007/Chatticure_chatApp_in_flutter_using_firebase.git
```

### 2️⃣ Install Dependencies

```bash
flutter pub get
```

### 3️⃣ Configure Firebase

1. Open: https://console.firebase.google.com  
2. Create a project  
3. Add Android / iOS apps  
4. Download the config files:

- google-services.json (Android)
- GoogleService-Info.plist (iOS)

Place them into:

- android/app/
- ios/Runner/

Enable:

- Authentication → Email/Password
- Firestore Database

## 🗂 Project Structure

```
lib/
 ├── main.dart          
 ├── screens/           
 ├── widgets/           
 └── services/          
assets/
 └── screenshots/       
```

## ▶️ Running the App

```bash
flutter run
```

## 🤝 Contributing

Contributions are welcome!
