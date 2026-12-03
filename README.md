<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="BellBoy: Flutter login flow: Splash screen and e-mail login for a delivery app, structured by feature with GetX." width="100%">
</picture>

<p align="center">
  <a href="https://flutter-sample-project.vercel.app"><img src="https://img.shields.io/badge/▶_Open_live_demo-02a9f4?style=for-the-badge" alt="Open live demo"></a>
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"> <img src="https://img.shields.io/badge/GetX-8A2BE2?style=flat-square" alt="GetX">
</p>

<table>
  <tr>
    <td width="50%" valign="top">🔐&nbsp; Branded splash screen that moves on to login</td>
    <td width="50%" valign="top">✉️&nbsp; E-mail login with live validation of the input</td>
  </tr>
  <tr>
    <td width="50%" valign="top">✉️&nbsp; Links to find your e-mail or reset your password</td>
    <td width="50%" valign="top">🔐&nbsp; Google Sign-In package wired in</td>
  </tr>
</table>

<h3 align="center">📸 Screens</h3>

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="docs/screens/01-splash.jpg"><img src="docs/screens/01-splash.jpg" alt="Splash: Branded launch screen" width="260"></a><br><b>Splash</b><br><sub>Branded launch screen</sub></td>
    <td width="50%" align="center" valign="top"><a href="docs/screens/02-log-in.jpg"><img src="docs/screens/02-log-in.jpg" alt="Log in: E-mail first login flow" width="260"></a><br><b>Log in</b><br><sub>E-mail first login flow</sub></td>
  </tr>
</table>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

```bash
git clone https://github.com/Zalbo-GJ/Flutter-sample-project.git
cd Flutter-sample-project
flutter pub get
flutter run
```

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| UI | Flutter, Material |
| State and routing | GetX |
| Auth | google_sign_in |

</details>

<details>
<summary><b>📁 Project structure</b></summary>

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

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>
