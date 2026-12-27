<img src="assets/icon.png" width="96" alt="">

# Полка · Polka

**Русский** · [English](#english)

Игровой лаунчер для Windows 11, в котором игры стоят на полке как коробки с дисками. Полка сама находит игры Steam, Epic Games и GOG, остальные добавляются файлом `.exe` или ярлыком. Полка бесплатная и некоммерческая.

### [Скачать Полку для Windows](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest)

[![Скачиваний](https://img.shields.io/github/downloads/sleeeeeeeeeepwalking/Polka_Launcher/total?label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&style=flat-square&color=f2a33a)](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases) [![Версия](https://img.shields.io/github/v/release/sleeeeeeeeeepwalking/Polka_Launcher?label=%D0%92%D0%B5%D1%80%D1%81%D0%B8%D1%8F&style=flat-square&color=2b3a40)](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest) [![Звёзд](https://img.shields.io/github/stars/sleeeeeeeeeepwalking/Polka_Launcher?label=%D0%97%D0%B2%D1%91%D0%B7%D0%B4&style=flat-square&color=2b3a40)](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/stargazers)

![Ночная комната](docs/img/ru-room.jpg)

- **Своя комната.** Обои, пол, полка, свет, мебель, картины, 13 готовых комнат и случайная. Вещи ставятся мышью куда угодно.
- **Диски.** Коробку можно взять в руки, покрутить и открыть. При запуске диск раскручивается.
- **Вся полка.** Шкаф со всей библиотекой, с поиском и порядком по цвету. Нескачанное из Steam ставится одной кнопкой.
- **Новые игры в плёнке.** Перед первым запуском бокс нужно распаковать.
- Время в игре, оценки, избранное, геймпад, русский и английский языки.

| | |
|---|---|
| ![Диски](docs/img/ru-discs.jpg) | ![Вся полка](docs/img/ru-cabinet.jpg) |
| ![Приветствие](docs/img/ru-welcome.jpg) | ![Обустройство](docs/img/ru-build.jpg) |

Игры на картинках выдуманные.

## Установка

1. Скачайте `Polka-Setup-3.30.0.exe` со [страницы выпуска](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest) и откройте. Права администратора не нужны.
2. Windows может показать синее окно «Система Windows защитила ваш компьютер»: у Полки пока нет платной цифровой подписи. Нажмите «Подробнее», затем «Выполнить в любом случае». Проверить, что файл настоящий, можно по контрольной сумме из описания выпуска.
3. Полка найдёт игры сама и предложит выбрать комнату.

Без установки: распакуйте `Polka-3.30.0-win.zip` и откройте `Polka.exe`.

Нужны Windows 11 (64 бита) и около 500 МБ места. Видеокарта желательна, но Полка откроется и без неё. На слабом компьютере включите в настройках «Беречь видеокарту».

Удаление: «Параметры», «Приложения», Polka. Комната и библиотека останутся в `%APPDATA%\Polka`, эту папку можно удалить вручную. Сами игры Полка не трогает.

## Что Полка отправляет в интернет

У Полки нет своего сервера, учётных записей, рекламы и слежки. Пароль от Steam она не спрашивает.

- **В магазин Steam** уходят номера игр Steam и названия игр Epic и GOG, чтобы получить обложки и описания. Отключается в настройках.
- **В SteamGridDB**, только если вы добавили свой ключ, уходят названия игр, их номера в Steam и то, что вы набрали в поиске. Ключ хранится зашифрованным средствами Windows.
- Журнал сбоев лежит на вашем компьютере (`%APPDATA%\Polka\polka.log`) и никуда не отправляется.

## Авторы и знаки

Steam, Epic Games, GOG, названия, логотипы и обложки игр принадлежат их владельцам, Полка с ними не связана. Модели, материалы, картины, звуки и шрифты со свободными лицензиями, полный список в [THIRD-PARTY.txt](THIRD-PARTY.txt).

---

# English

A game launcher for Windows 11 that puts your games on a shelf as disc cases. Polka finds Steam, Epic Games and GOG games by itself; add the rest with an `.exe` file or a shortcut. Polka is free and non-commercial.

### [Download Polka for Windows](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest)

[![Downloads](https://img.shields.io/github/downloads/sleeeeeeeeeepwalking/Polka_Launcher/total?label=Downloads&style=flat-square&color=f2a33a)](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases) [![Version](https://img.shields.io/github/v/release/sleeeeeeeeeepwalking/Polka_Launcher?label=Version&style=flat-square&color=2b3a40)](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest) [![Stars](https://img.shields.io/github/stars/sleeeeeeeeeepwalking/Polka_Launcher?label=Stars&style=flat-square&color=2b3a40)](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/stargazers)

![Night room](docs/img/en-room.jpg)

- **Your own room.** Wallpaper, floor, shelf, lights, furniture, paintings, 13 ready-made rooms and a random one. Put things anywhere with the mouse.
- **Discs.** Pick up a case, turn it around and open it. The disc spins up when you press Play.
- **All games.** A cabinet with your whole library, with search and sorting by color. Install Steam games you have not downloaded yet with one button.
- **New games come wrapped.** Unwrap the case before the first launch.
- Play time, ratings, favorites, gamepad support, English and Russian.

| | |
|---|---|
| ![Discs](docs/img/en-discs.jpg) | ![All games](docs/img/en-cabinet.jpg) |
| ![Welcome](docs/img/en-welcome.jpg) | ![Furnishing](docs/img/en-build.jpg) |

The games in the pictures are made up.

## Install

1. Download `Polka-Setup-3.30.0.exe` from the [release page](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest) and open it. No administrator rights needed.
2. Windows may show a blue “Windows protected your PC” window, because Polka does not have a paid digital signature yet. Click “More info”, then “Run anyway”. You can check that the file is genuine with the checksum in the release notes.
3. Polka finds your games and lets you pick a room.

Without installing: unpack `Polka-3.30.0-win.zip` and open `Polka.exe`.

You need Windows 11 (64-bit) and about 500 MB of space. A graphics card is recommended, but Polka opens without one. On a slow computer, turn on “Go easy on the graphics card” in Settings.

To uninstall: Settings, Apps, Polka. Your room and library stay in `%APPDATA%\Polka`; you can delete that folder yourself. Polka never touches the games.

## What Polka sends to the internet

Polka has no server of its own, no accounts, no ads and no tracking. It never asks for your Steam password.

- **The Steam store** receives Steam game numbers and the titles of Epic and GOG games, to get covers and descriptions. You can turn this off in Settings.
- **SteamGridDB**, only if you add your own key, receives game titles, their Steam numbers and what you type in the search. The key is stored encrypted by Windows.
- The crash log stays on your computer (`%APPDATA%\Polka\polka.log`) and is never sent.

## Credits and trademarks

Steam, Epic Games, GOG and all game names, logos and covers belong to their owners. Polka is not affiliated with them. Models, materials, paintings, sounds and fonts come under free licenses; the full list is in [THIRD-PARTY.txt](THIRD-PARTY.txt).
