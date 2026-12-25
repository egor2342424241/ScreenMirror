<div align="center">

<img src="assets/logo.svg" alt="ScreenMirror logo" width="88"><br>
<img src="assets/banner.svg" alt="ScreenMirror — Android screen to Windows PC" width="100%">

[![Version](https://img.shields.io/badge/version-1.4-7c6cff?style=flat-square)](https://github.com/egor2342424241/ScreenMirror/tree/main)
[![Platform](https://img.shields.io/badge/platform-Android%20%2B%20Windows-38bdf8?style=flat-square)](https://github.com/egor2342424241/ScreenMirror)
[![License](https://img.shields.io/badge/license-not%20specified-lightgrey?style=flat-square)](https://github.com/egor2342424241/ScreenMirror)

**ScreenMirror** — проект для трансляции экрана Android-устройства на компьютер с Windows.

[Релиз v1.4](https://github.com/egor2342424241/ScreenMirror/releases/tag/v1.4) · [Скачать Android APK](ScreenMirror-1.4.apk) · [Скачать Windows-клиент](ScreenMirror-PC-1.4.exe) · [Документация](docs/)

</div>

> **Важно:** в репозитории размещены предоставленные сборки версии **1.4**. Совместимость, сетевой протокол и фактические сценарии работы ещё требуют проверки на реальных устройствах.

## 📦 Файлы

| Компонент | Файл |
|---|---|
| Android | [ScreenMirror-1.4.apk](ScreenMirror-1.4.apk) |
| Windows | [ScreenMirror-PC-1.4.exe](ScreenMirror-PC-1.4.exe) |

## 🚀 Установка

1. Скачайте APK на Android-устройство и установите его.
2. Скачайте EXE на компьютер с Windows и запустите клиент.
3. Откройте оба приложения и следуйте подсказкам внутри них.
4. Выдавайте разрешения Android только после того, как ознакомитесь с их назначением.

Названия кнопок, требования к сети и точный порядок подключения могут отличаться в зависимости от реализации сборки 1.4; подтверждённая пошаговая инструкция будет добавлена после тестирования.

## 🖼️ Скриншоты

Скриншоты реального интерфейса пока не добавлены. Требования к кадрам и способу их подготовки собраны в [руководстве по скриншотам](docs/SCREENSHOTS.md). После получения снимков Android-приложения и Windows-клиента они будут размещены здесь — иллюстрации не подменяют реальные снимки интерфейса.

## 🔍 Предварительный технический анализ

В APK статически обнаружены ссылки на Android MediaProjection, VirtualDisplay, MediaCodec (H.264), TCP/UDP-сокеты и AccessibilityService. Это указывает на присутствие компонентов захвата/кодирования экрана, сетевого обмена и потенциального управления устройством, но само по себе **не подтверждает**, что все эти функции доступны или корректно работают в сборке.

Подробности: [технические заметки версии 1.4](docs/VERSION-1.4.md).

## 🔐 Безопасность

Перед использованием ознакомьтесь с [заметками о разрешениях и безопасности](docs/SECURITY.md). Не предоставляйте приложению специальные разрешения, если не понимаете, для чего они нужны. Не используйте приложение в недоверенной сети без понимания того, как защищается передаваемый поток.

## 🧾 Контрольные суммы SHA-256

| Файл | SHA-256 |
|---|---|
| Windows EXE | `ff15bd9fba0bacf19e74541338697f811ffc16e319c314a1d6892174c6bbe871` |
| Android APK | `34a7d7491e933f4da81114b423a2d3cb1a11e55f541cbf87082e72800c64dbc8` |

## 🐛 Сообщить об ошибке

Создайте [Issue](https://github.com/egor2342424241/ScreenMirror/issues) и укажите:
- модель телефона и версию Android;
- версию Windows;
- версии APK и EXE;
- способ подключения;
- последовательность действий и текст ошибки.

Не публикуйте пароли, токены, IP-адреса из частных сетей и другие секретные данные.

## 📚 Документы

- [Безопасность и разрешения](docs/SECURITY.md)
- [Технические заметки 1.4](docs/VERSION-1.4.md)
- [Добавление файлов в GitHub Release](docs/RELEASE-ASSETS.md)
- [История изменений](CHANGELOG.md)

---

<div align="center">
<sub>ScreenMirror • Android to Windows</sub>
</div>
