<div align="center">

# BellBoy: Flutter login flow

**Splash screen and e-mail login for a delivery app, structured by feature with GetX.**

<a href="https://flutter-sample-project.vercel.app"><img src="https://img.shields.io/badge/Live_demo-flutter--sample--project.vercel.app-000?style=for-the-badge&logo=vercel" alt="Live demo"></a>

<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"> <img src="https://img.shields.io/badge/GetX-8A2BE2?style=flat-square" alt="GetX">

</div>

<br>

<p align="center"><a href="https://flutter-sample-project.vercel.app"><img src="docs/screenshot.jpg" alt="BellBoy login screen" width="320"></a></p>

## About

A sample Flutter project for an app called BellBoy. It shows a branded splash screen and then a login screen where the button stays disabled until a valid e-mail is entered. State and navigation are handled with GetX, and the code is split into feature folders.

## Features

- Branded splash screen that moves on to login
- E-mail login with live validation of the input
- Links to find your e-mail or reset your password
- Google Sign-In package wired in

## Run it locally

```bash
git clone https://github.com/Zalbo-GJ/Flutter-sample-project.git
cd Flutter-sample-project
flutter pub get
flutter run
```

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | Flutter, Material |
| State and routing | GetX |
| Auth | google_sign_in |

## Project structure

```text
lib/
  features/
    core/utils/app_colors.dart
    splash_page/presentation/splash_page.dart
    login_page/presentation/
      GetX/login_controller.dart
      screen/login_page.dart
  main.dart
```

---

<sub>Built by <a href="https://github.com/Zalbo-GJ">Zalbo</a>.</sub>
