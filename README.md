# fb2less (v1.0.8)
**21 December 2026**

[English](#english) | [Русский](#русский)

---

## English

Advanced terminal-based eBook reader for FB2, EPUB, and TXT formats with multilingual support.

### Features
* **Multi-format Support**: FB2, EPUB, and TXT. Direct reading from ZIP archives.
* **Smart Parsing**: Enhanced EPUB rendering that handles complex layouts and properly reconstructs paragraph breaks.
* **Multilingual Interface**: Full support for **English**, **Russian**, and **German** (toggle instantly with `K`).
* **Advanced Library**:
  * Persistent reading history and per-book settings.
  * Interactive library manager (`L`) with search and smart sorting.
  * **Sorting**: Organize your collection by **Title**, **Author**, or **Series** (`s`).
* **Voice Reading (TTS)**:
  * Gapless line-by-line speech generation (`V`) with background RAM pre-buffering for smooth transitions.
  * **Dynamic Engines & Voices**: Switch between `RHVoice`, `piper-tts` (neural voices), `spd-say`, and `espeak-ng` dynamically. Select any installed voice via an interactive, scrollable popup menu.
  * **Sleep Timer**: Built-in countdown timer (`T`, 15–60 min) that automatically stops TTS or auto-scroll and saves your reading position.
  * **Audiobook Export**: Export the current chapter or the entire book (as a single file or split by chapters) into `.ogg` or `.mp3` with metadata tags (`A`).
  * **Visual Focus**: The currently read line is highlighted in real-time.
  * **Smart Pagination**: Automatically turns pages as the narrator finishes the text.
  * **Multilingual Voices**: Automatically synchronizes the reading language with the selected system voice.
  * **Adjustable Speed**: Change speech rate (50% to 200%) on the fly in settings.
* **Rich Navigation**:
  * Chapter navigation (`[` / `]`) and Table of Contents (`t`).
  * Search within books (`/`) and bookmarks manager (`M`).
  * Interactive status bar with progress percentage and visual bar `[███  ]`.
* **Visual Customization**:
  * **3 Border Styles**: Toggle between no borders, a window-frame, or text-focused borders (`B`) for a focused reading experience.
  * **5 Flip Animations**: Various page-turn effects (`e`) from instant to sliding.
  * **Dynamic Theming**: On-the-fly adjustments for Text, Background, and Header colors (`c`, `b`, `v`).
  * **Adjustable Layout**: Change text width and alignment to fit any terminal size.
* **Auto-scroll**: Hands-free reading with adjustable speed.
* **Footnotes**: Instant access to footnotes and links in a popup window (`f`).
* **Documentation**: Manual pages (man) available in both English and Russian.

### Screenshots
[<img src="screenshots/01.png" width="400">](screenshots/01.png) [<img src="screenshots/02.png" width="400">](screenshots/02.png)
[<img src="screenshots/03.png" width="400">](screenshots/03.png) [<img src="screenshots/04.png" width="400">](screenshots/04.png)

### Installation (Arch Linux)
```bash
git clone https://github.com/1mesles1/fb2less
cd fb2less
makepkg -si
```

### Ubuntu / Debian (Build from source)
1. Install build tools:
   ```bash
   sudo apt update && sudo apt install python3-build python3-installer git
   ```
2. Clone and build:
   ```bash
   git clone https://github.com/1mesles1/fb2less
   cd fb2less
   python3 -m build --wheel --no-isolation
   ```
3. Install package and manual pages:
   ```bash
   sudo python3 -m installer dist/*.whl
   sudo cp fb2less.1 /usr/share/man/man1/
   sudo mkdir -p /usr/share/man/ru/man1
   sudo cp fb2less.ru.1 /usr/share/man/ru/man1/fb2less.1
   ```

### Usage
```bash
fb2less [file]
```

### Requirements
For the **Voice Reading (TTS)** and **Audiobook Export** features:
* **Linux**: `rhvoice` (`RHVoice-test`), `speech-dispatcher` (`spd-say`), `espeak-ng`, or `piper-tts` (for neural voices), plus `paplay`/`aplay` for audio playback.
* **Audio Export**: `ffmpeg` (with `libvorbis` / `libmp3lame` support) to export chapters or full books to `.ogg` / `.mp3`.

---

## Русский

Продвинутая консольная читалка электронных книг в форматах FB2, EPUB и TXT с многоязычной поддержкой.

### Особенности
* **Поддержка форматов**: FB2, EPUB и TXT. Прямое чтение из ZIP-архивов без ручной распаковки.
* **Умный парсинг**: Улучшенный рендеринг EPUB со сложной вёрсткой и корректным восстановлением абзацев.
* **Многоязычный интерфейс**: Полная поддержка **английского**, **русского** и **немецкого** языков (мгновенное переключение клавишей `K`).
* **Продвинутая библиотека**:
  * Сохранение позиции чтения и индивидуальных настроек для каждой книги.
  * Интерактивный менеджер библиотеки (`L`) с поиском и умной сортировкой.
  * **Сортировка**: Упорядочивание коллекции по **Названию**, **Автору** или **Циклу (серии)** (`s`).
* **Озвучка текста (TTS)**:
  * Бесшовная построчная генерация речи (`V`) с фоновой предбуферизацией в RAM для плавных переходов.
  * **Динамические движки и голоса**: Переключение между `RHVoice`, `piper-tts` (нейроголоса), `spd-say` и `espeak-ng` на лету. Выбор любого установленного голоса через интерактивное прокручиваемое окно.
  * **Таймер сна**: Встроенный таймер обратного отсчёта (`T`, 15–60 мин), который автоматически останавливает озвучку или автопрокрутку и сохраняет позицию чтения.
  * **Экспорт аудиокниг**: Сохранение текущей главы или всей книги (одним файлом или с разбивкой по главам) в `.ogg` или `.mp3` с метаданными (`A`).
  * **Визуальный фокус**: Текущая озвучиваемая строка подсвечивается в реальном времени.
  * **Умное перелистывание**: Автоматический переход на следующую страницу по мере чтения текста диктором.
  * **Синхронизация языка**: Автоматическая подстройка языка чтения под выбранный системный голос.
  * **Регулировка скорости**: Изменение темпа речи (от 50% до 200%) на лету в настройках.
* **Гибкая навигация**:
  * Переход по главам (`[` / `]`) и интерактивное оглавление (`t`).
  * Поиск по тексту книги (`/`) и менеджер закладок (`M`).
  * Интерактивная строка состояния с процентом прогресса и визуальной шкалой `[███  ]`.
* **Визуальная кастомизация**:
  * **3 стиля рамок**: Переключение между режимом без рамок, общей рамкой окна или акцентом на текстовом блоке (`B`).
  * **5 анимаций перелистывания**: Различные эффекты смены страниц (`e`) — от мгновенного до плавного сдвига.
  * **Динамические темы**: Смена цветов текста, фона и заголовков на лету (`c`, `b`, `v`).
  * **Настройка макета**: Изменение ширины текстового блока и выравнивания под любой размер терминала.
* **Автопрокрутка**: Чтение без участия рук с настраиваемой скоростью.
* **Сноски**: Мгновенный просмотр сносок и ссылок во всплывающем окне (`f`).
* **Документация**: Справочные страницы (`man`) на английском и русском языках.

### Скриншоты
[<img src="screenshots/01.png" width="400">](screenshots/01.png) [<img src="screenshots/02.png" width="400">](screenshots/02.png)
[<img src="screenshots/03.png" width="400">](screenshots/03.png) [<img src="screenshots/04.png" width="400">](screenshots/04.png)

### Установка (Arch Linux)
```bash
git clone https://github.com/1mesles1/fb2less
cd fb2less
makepkg -si
```

### Ubuntu / Debian (сборка из исходников)
1. Установите инструменты сборки:
   ```bash
   sudo apt update && sudo apt install python3-build python3-installer git
   ```
2. Клонируйте репозиторий и соберите пакет:
   ```bash
   git clone https://github.com/1mesles1/fb2less
   cd fb2less
   python3 -m build --wheel --no-isolation
   ```
3. Установите пакет и страницы руководства (`man`):
   ```bash
   sudo python3 -m installer dist/*.whl
   sudo cp fb2less.1 /usr/share/man/man1/
   sudo mkdir -p /usr/share/man/ru/man1
   sudo cp fb2less.ru.1 /usr/share/man/ru/man1/fb2less.1
   ```

### Запуск
```bash
fb2less [файл]
```

### Требования
Для работы функций **озвучки (TTS)** и **экспорта аудиокниг**:
* **Linux**: `rhvoice` (`RHVoice-test`), `speech-dispatcher` (`spd-say`), `espeak-ng` или `piper-tts` (для нейроголосов), а также `paplay` / `aplay` для воспроизведения звука.
* **Экспорт аудио**: `ffmpeg` (с поддержкой `libvorbis` / `libmp3lame`) для сохранения глав или целых книг в `.ogg` / `.mp3`.

