# 👾 Space Invaders

[![Language](https://img.shields.io/github/languages/top/nasibullo03/space-invaders-game?logo=cplusplus&label=C%2B%2B)](https://github.com/nasibullo03/space-invaders-game)
[![Repo size](https://img.shields.io/github/repo-size/nasibullo03/space-invaders-game?logo=github)](https://github.com/nasibullo03/space-invaders-game)
[![Commits](https://img.shields.io/github/commit-activity/m/nasibullo03/space-invaders-game?logo=git)](https://github.com/nasibullo03/space-invaders-game/commits/main)
[![Last commit](https://img.shields.io/github/last-commit/nasibullo03/space-invaders-game?logo=github)](https://github.com/nasibullo03/space-invaders-game/commits/main)
[![Issues](https://img.shields.io/github/issues/nasibullo03/space-invaders-game?logo=github)](https://github.com/nasibullo03/space-invaders-game/issues)
[![Stars](https://img.shields.io/github/stars/nasibullo03/space-invaders-game?style=social&logo=github)](https://github.com/nasibullo03/space-invaders-game/stargazers)
[![License](https://img.shields.io/github/license/nasibullo03/space-invaders-game?style=flat-square)](https://github.com/nasibullo03/space-invaders-game/blob/main/LICENSE)

![Game demo](images/demo.gif)

---

## 🧾 GitHub stats

> All badges are served by [shields.io](https://shields.io) and update automatically from the repository — no third-party card service required.

[![Stars](https://img.shields.io/github/stars/nasibullo03/space-invaders-game?style=for-the-badge&logo=github&logoColor=white&color=181717)](https://github.com/nasibullo03/space-invaders-game/stargazers)
[![Forks](https://img.shields.io/github/forks/nasibullo03/space-invaders-game?style=for-the-badge&logo=github&logoColor=white&color=181717)](https://github.com/nasibullo03/space-invaders-game/forks)
[![Issues](https://img.shields.io/github/issues/nasibullo03/space-invaders-game?style=for-the-badge&logo=github&logoColor=white&color=181717)](https://github.com/nasibullo03/space-invaders-game/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/nasibullo03/space-invaders-game?style=for-the-badge&logo=github&logoColor=white&color=181717)](https://github.com/nasibullo03/space-invaders-game/pulls)
[![Last commit](https://img.shields.io/github/last-commit/nasibullo03/space-invaders-game?style=for-the-badge&logo=git&logoColor=white&color=6e7781)](https://github.com/nasibullo03/space-invaders-game/commits/main)

### Top languages

[![C++](https://img.shields.io/badge/language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus&logoColor=white)](https://github.com/nasibullo03/space-invaders-game)

---

<!-- ============================================================ -->
<!--  LANGUAGE SWITCHER — click a summary to switch the language  -->
<!--  English is open by default.                                 -->
<!-- ============================================================ -->

<details open>
<summary><strong>🇬🇧 English</strong> — click to expand / collapse</summary>
<br/>

## 📖 About the game

You control a cannon at the bottom of the screen. Invaders descend from the top, moving in a zigzag pattern, dropping lower and periodically releasing bombs. Your goal is to destroy all the aliens, keep them from reaching you, and preserve as many lives as possible.

The game blends the nostalgic gameplay of the original with its own additions: an animated background, a "living" title, explosions, protective barriers and a results screen.

---

## ✨ Features

- 🚀 **Cannon control** — move left/right and shoot upward
- 👾 **9 types of invaders** with different sprites
- 🧠 **Smart enemy movement** — zigzag descent down columns with pauses so they don't collide with each other
- 💣 **Bombs** — invaders drop bombs every 15 seconds
- 🛡️ **Protective barriers** — shelters to hide behind from shots
- 💥 **Explosion animation** — 50-frame animation when destroying a target
- 🌌 **Animated background** — 25 frames of space
- ✨ **"SPACE INVADERS" living title** — letters animate individually on start
- 📊 **Scoring system** — +10 for each destroyed invader
- ❤️ **Lives system** — 3 lives, lose them all and it's Game Over
- 🖥️ **Game Over screen** — shows your final score and offers to restart
- 🎮 **Animated start menu** with the title

---

## 🎮 Controls

| Key | Action |
|:---|:---|
| `←` / `A` / `Num 4` / `Numpad 4` | Move left |
| `→` / `D` / `Num 6` / `Numpad 6` | Move right |
| `↑` / `W` / `Num 8` / `Numpad 8` / `Space` | Shoot |
| `Enter` | Start a new game |
| `Esc` | Close the window |

> Controls are duplicated across arrow keys, WASD and the numeric keypad — comfortable on any layout.

---

## ⚙️ Technical details

| Parameter | Value |
|:---|:---|
| Language | C++ |
| Graphics library | SFML 2.5.1 |
| Window resolution | 1000 × 600 |
| Build | Visual Studio (vcxproj) |
| Encoding | MultiByte (`_MBCS`) |

### Project structure

```
space-invaders-game/
├── SpaceInvadersApp.cpp      # all game logic (single file)
├── Space invaders.sln        # Visual Studio solution
├── Space invaders.vcxproj    # Visual Studio project
├── images/                   # sprites, background, explosions, demo gif
│   ├── bg/                   # background frames
│   ├── explosion/            # explosion frames
│   ├── inviders/             # invader sprites
│   └── demo.gif              # gameplay demo
└── fonts/                    # pixel fonts (CubicPixel etc.)
```

---

## 🚀 Running

### Requirements

- Windows
- Visual Studio (with C++ desktop development support)
- [SFML 2.5.1](https://www.sfml-dev.org/download/sfml/2.5.1/) — `.lib` libraries and headers

### Build

1. Open `Space invaders.sln` in Visual Studio.
2. Set the SFML paths in the project properties:
   - **C/C++ → General → Additional Include Directories** → SFML `include` folder
   - **Linker → General → Additional Library Directories** → SFML `lib` folder (x86 or x64 for your configuration)
   - **Linker → Input → Additional Dependencies** — add the required SFML libraries (`sfml-graphics.lib`, `sfml-window.lib`, `sfml-system.lib`, etc.)
3. Build the solution (`F5` or `Ctrl + F5`).
4. Run — the window opens immediately; press `Enter` to start.

> ⚠️ The SFML paths in the `.vcxproj` currently point to the developer's folders (`C:\Users\student\...`, `D:\nasibullo\...`). Replace them with your own before building.

---

## 🎯 Game loop

1. **Start** — animated "SPACE INVADERS" title, press `Enter`.
2. **Battle** — destroy invaders, hide behind barriers, dodge bombs.
3. **Game Over** — when lives run out, your final score is shown.
4. **New game** — press `Enter` to play again.

---

## 📸 Screenshots

| Gameplay | Menu / Game Over |
|:---:|:---:|
| ![Gameplay](images/demo.gif) | Animated title and results screen in the code |

---

## 🗒️ Note

The game is **not a full release** — it is a study project created to pass an exam in the "Programming" course at KemSU (Kemerovo State University). The code lives in a single file and was written within the scope of the assigned tasks, so the architecture doesn't claim to be ideal — but everything works and clearly demonstrates the basics: game loop, collisions, animation, and working with graphics and user input in SFML.

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for the full text.

> You are free to use, modify, and distribute the code, including for commercial purposes, as long as the copyright notice and permission notice are included.

---

*Made with 💜 for the Programming exam, KemSU*

</details>

<details>
<summary><strong>🇷🇺 Русский</strong> — нажмите, чтобы развернуть / свернуть</summary>
<br/>

## 📖 О игре

Вы управляете пушкой в нижней части экрана. Сверху наступают захватчики, которые движутся зигзагом, спускаются всё ниже и периодически сбрасывают бомбы. Ваша задача — уничтожить всех пришельцев, не дать им добраться до вас и сохранить как можно больше жизней.

Игра сочетает ностальгический геймплей оригинала с собственными доработками: анимированным фоном, живым заголовком, взрывами, защитными барьерами и экраном результатов.

---

## ✨ Возможности

- 🚀 **Управление пушкой** — движение влево/вправо и стрельба вверх
- 👾 **9 видов захватчиков** с разными спрайтами
- 🧠 **Умное движение врагов** — зигзагообразный спуск по колоннам с остановками, чтобы не сталкиваться друг с другом
- 💣 **Бомбы** — захватчики сбрасывают бомбы каждые 15 секунд
- 🛡️ **Защитные барьеры** — укрытия, за которыми можно прятаться от выстрелов
- 💥 **Анимация взрывов** — 50-кадровая анимация при уничтожении цели
- 🌌 **Анимированный фон** — 25 кадров космоса
- ✨ **Живой заголовок «SPACE INVADERS»** — буквы по отдельности анимируются при старте
- 📊 **Система очков** — +10 за каждого уничтоженного захватчика
- ❤️ **Система жизней** — 3 жизни, при потере всех — экран Game Over
- 🖥️ **Экран Game Over** — показывает набранный счёт и предлагает начать заново
- 🎮 **Меню старта игры** с анимированным названием

---

## 🎮 Управление

| Клавиша | Действие |
|:---|:---|
| `←` / `A` / `Num 4` / `Numpad 4` | Движение влево |
| `→` / `D` / `Num 6` / `Numpad 6` | Движение вправо |
| `↑` / `W` / `Num 8` / `Numpad 8` / `Space` | Выстрел |
| `Enter` | Начать новую игру |
| `Esc` | Закрыть окно |

> Управление продублировано на стрелки, WASD и цифровую клавиатуру — удобно играть на любой раскладке.

---

## ⚙️ Технические детали

| Параметр | Значение |
|:---|:---|
| Язык | C++ |
| Графическая библиотека | SFML 2.5.1 |
| Разрешение окна | 1000 × 600 |
| Сборка | Visual Studio (vcxproj) |
| Кодировка | MultiByte (`_MBCS`) |

### Структура проекта

```
space-invaders-game/
├── SpaceInvadersApp.cpp      # вся логика игры (один файл)
├── Space invaders.sln        # решение Visual Studio
├── Space invaders.vcxproj    # проект Visual Studio
├── images/                   # спрайты, фон, взрывы, демо-гифка
│   ├── bg/                   # кадры фона
│   ├── explosion/            # кадры взрыва
│   ├── inviders/             # спрайты захватчиков
│   └── demo.gif              # демонстрация геймплея
└── fonts/                    # пиксельные шрифты (CubicPixel и др.)
```

---

## 🚀 Запуск

### Требования

- Windows
- Visual Studio (с поддержкой C++ desktop-разработки)
- [SFML 2.5.1](https://www.sfml-dev.org/download/sfml/2.5.1/) — библиотеки `.lib` и заголовки

### Сборка

1. Откройте `Space invaders.sln` в Visual Studio.
2. Укажите пути к SFML в свойствах проекта:
   - **C/C++ → Общие → Дополнительные каталоги включаемых файлов** → папка `include` SFML
   - **Компоновщик → Общие → Дополнительные каталоги библиотек** → папка `lib` SFML (x86 или x64 под вашу конфигурацию)
   - **Компоновщик → Ввод → Дополнительные зависимости** — добавьте нужные библиотеки SFML (`sfml-graphics.lib`, `sfml-window.lib`, `sfml-system.lib` и т.д.)
3. Соберите решение (`F5` или `Ctrl + F5`).
4. Запустите — окно откроется сразу, для старта нажмите `Enter`.

> ⚠️ Пути к SFML в файле `.vcxproj` сейчас указывают на каталоги разработчика (`C:\Users\student\...`, `D:\nasibullo\...`). Перед сборкой замените их на свои.

---

## 🎯 Игровой цикл

1. **Старт** — анимированный заголовок «SPACE INVADERS», нажмите `Enter`.
2. **Бой** — уничтожайте захватчиков, прячьтесь за барьерами, уклоняйтесь от бомб.
3. **Game Over** — когда жизни закончатся, покажется итоговый счёт.
4. **Новая игра** — нажмите `Enter`, чтобы сыграть ещё раз.

---

## 📸 Скриншоты

| Геймплей | Меню / Game Over |
|:---:|:---:|
| ![Геймплей](images/demo.gif) | Анимированный заголовок и экран результатов в коде |

---

## 🗒️ Примечание

Игра **не является полноценным релизом** — это учебная работа, созданная для сдачи экзамена по предмету «Программирование» в КемГУ. Код находится в одном файле и написан в рамках поставленных задач, поэтому архитектура не претендует на идеальную — зато всё работает и наглядно демонстрирует основы: игровой цикл, коллизии, анимацию, работу с графикой и пользовательским вводом в SFML.

---

## 📄 Лицензия

Проект распространяется под лицензией **MIT** — полный текст в файле [LICENSE](LICENSE).

> Можно свободно использовать, изменять и распространять код, в том числе в коммерческих целях, при условии сохранения уведомления об авторских правах и разрешения.

---

*Сделано с 💜 для экзамена по программированию, КемГУ*

</details>