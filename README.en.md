<p align="right"><a href="README.md">Русский</a> · <b>English</b></p>

<p align="center"><a href="https://sleeeeeeeeeepwalking.github.io/Polka_Launcher/?lang=en"><img src="docs/img/en-hero.jpg" alt="Polka"></a></p>

<p align="center">A game launcher for Windows 11. Polka finds your Steam, Epic Games and GOG games<br>and puts them on a shelf in a room you build yourself. Free, no ads.</p>

<p align="center"><a href="https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/download/v3.30.0/Polka-Setup-3.30.0.exe"><img width="320" src="docs/img/en-download.png" alt="Download Polka for Windows"></a></p>

<p align="center"><a href="https://sleeeeeeeeeepwalking.github.io/Polka_Launcher/?lang=en"><b>Website</b></a> · <a href="https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/download/v3.30.0/Polka-3.30.0-win.zip">No installation (zip)</a> · <a href="https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases">All versions</a> · <a href="#key">Covers: how to get a key</a> · <a href="#support">Support Polka</a></p>

<p align="center"><a href="https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases"><img height="24" alt="downloads" src="https://flat.badgen.net/github/assets-dl/sleeeeeeeeeepwalking/Polka_Launcher?color=f2a33a&labelColor=17181b&label=downloads"></a> <a href="https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest"><img height="24" alt="version" src="https://flat.badgen.net/badge/version/3.30.0/2f4a8a?labelColor=17181b"></a> <a href="https://github.com/sleeeeeeeeeepwalking/Polka_Launcher"><img height="24" alt="stars" src="https://flat.badgen.net/github/stars/sleeeeeeeeeepwalking/Polka_Launcher?color=2f4a8a&labelColor=17181b&label=stars"></a></p>

<br>

<table>
<tr><td width="50%" valign="top"><img src="docs/img/en-welcome.jpg" alt="Your own room"><h3>Your own room</h3><p>Wallpaper, floor, lights, furniture and paintings. Put things anywhere with the mouse.</p></td><td width="50%" valign="top"><img src="docs/img/en-discs.jpg" alt="Games as discs"><h3>Games as discs</h3><p>Pick up a case, turn it around and open it. The disc spins up when you press Play.</p></td></tr>
<tr><td width="50%" valign="top"><img src="docs/img/en-cabinet.jpg" alt="Your whole library in a cabinet"><h3>Your whole library in a cabinet</h3><p>Search, sorting by color, play time. Install Steam games you have not downloaded yet with one button.</p></td><td width="50%" valign="top"><img src="docs/img/en-build.jpg" alt="Furnishing"><h3>Furnishing</h3><p>A catalog of furniture, lamps, frames and trinkets. New games come wrapped, so unwrap them first.</p></td></tr>
</table>

## 13 ready-made rooms, the rest is yours

Pick a room on the first launch and change any part of it.

<img src="docs/img/en-rooms.jpg" alt="13 ready-made rooms, the rest is yours">

<sub>The games in the pictures are made up.</sub>

## Install

1. Download [Polka-Setup-3.30.0.exe](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/download/v3.30.0/Polka-Setup-3.30.0.exe) and open it. No administrator rights needed.
2. If Windows shows a blue “Windows protected your PC” window, click “More info”, then “Run anyway”. Polka does not have a paid digital signature yet. File checksums are [on the release page](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/releases/latest).
3. Polka finds your games and lets you pick a room.

You need Windows 11 (64-bit) and about 500 MB of space. On a slow computer, turn on “Go easy on the graphics card” in Settings.

<a name="key"></a>
## Covers: how to get a SteamGridDB key

The key lets Polka look for covers, logos and posters on [SteamGridDB](https://www.steamgriddb.com/). It is free. Polka works without it too, and it does not need a key from Steam itself.

1. Open the [SteamGridDB login page](https://www.steamgriddb.com/login) and click **Login via Steam**. Type your password only on the Steam site: the address must be `steamcommunity.com`.
2. Open [Preferences → API](https://www.steamgriddb.com/profile/preferences/api).
3. Create a key if there is none yet, and copy it.
4. In Polka, open **Settings → Covers**, paste the key and click **Add**.

Covers start downloading by themselves. Do not show the key to anyone: it is personal. You can remove it from Polka in the same place.

<a name="support"></a>
## Support Polka

<p align="center">Polka is free, with every feature open to everyone.<br>If you like it, you can support its development with any amount.</p>

<p align="center"><a href="https://pay.cloudtips.ru/p/6ec08381"><img width="320" src="docs/img/en-donate.png" alt="Support Polka"></a></p>

## Questions

<details>
<summary><b>What Polka sends to the internet</b></summary>
<br>

Polka has no server of its own, no accounts, no ads and no tracking. It never asks for your Steam password.

- **The Steam store** receives Steam game numbers and the titles of Epic and GOG games, to get covers and descriptions. You can turn this off in Settings.
- **SteamGridDB**, only if you add your own key, receives game titles, their Steam numbers and what you type in the search. The key is stored encrypted by Windows.
- The crash log stays on your computer (`%APPDATA%\Polka\polka.log`) and is never sent.
</details>

<details>
<summary><b>How to update Polka</b></summary>
<br>

Download the new version and install it over the old one. Your room and library will stay.
</details>

<details>
<summary><b>How to uninstall Polka</b></summary>
<br>

Settings, Apps, Polka. Your room and library stay in `%APPDATA%\Polka`; you can delete that folder yourself. Polka never touches the games.
</details>

<details>
<summary><b>Found a bug or have an idea</b></summary>
<br>

[Write here](https://github.com/sleeeeeeeeeepwalking/Polka_Launcher/issues/new), ideally with a screenshot.
</details>

---

<sub>Steam, Epic Games, GOG and all game names, logos and covers belong to their owners. Polka is not affiliated with them. Models, materials, paintings, sounds and fonts come under free licenses: <a href="THIRD-PARTY.txt">full list</a>.</sub>
