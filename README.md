# News / Feeds Reader

A lightweight Perl + GTK3 desktop feeds reader, media watcher, git tracker, and notification watcher written in Perl.

## Features

- **Smart desktop notifications**: Get alerted only about what matters—matching per-source or global "Always Watch" keywords/regex, newly pushed Git tags, or new media/feed items—with clickable notifications (including media previews) that jump straight to the item.
- **Multiple source types**:
  - **RSS / Atom** feeds
  - **HTML pages** without RSS (regex-filtered link extraction)
  - **Media watchers** for image galleries, wallpapers, and YouTube channels/playlists with inline image previews
  - **Git repositories** tracking recent commits and newly published tags
- **Smart views & categories**: All Unread, Watch Alerts, Starred, and custom sortable categories with per-source favicons.
- **Background monitoring**: System tray icon with configurable per-source update intervals.
- **Fast search & organization**: Instant keyword or `/regex/` filtering, auto-mark-as-read, pagination, and automatic pruning of old read articles.
- **Portable config & cache**: JSON configuration (`~/.config/rss-watcher-perl-gtk/config.json`) with import/export, and SQLite/media/favicon cache (`~/.cache/rss-watcher-perl-gtk/`).

## Screenshots

### Main Interface
![Main Interface](screenshots/interface-main.webp)

### Reading Articles
![News Reading](screenshots/interface-news-reading.webp)

### Media & Screenshot Threads
![Media Watcher](screenshots/interface-screenshots-threads.webp)

### YouTube Channels & Playlists
![YouTube Feeds](screenshots/interface-youtube.webp)

### Watch Alerts & Desktop Notifications
![Watch Notification Popup](screenshots/interface-popup-watching.webp)

## Installation (Debian)

```bash
sudo apt install perl libgtk3-perl libglib-perl libdbi-perl libdbd-sqlite3-perl \
  libwww-perl liblwp-protocol-https-perl libxml-libxml-perl liburi-perl \
  libhtml-parser-perl libjson-pp-perl libhttp-date-perl libnotify-bin xdg-utils git
```

*(Note: `git` is only required if you add Git repository sources.)*

## Usage

```bash
./tree/usr/bin/elive-feeds-reader
```

Pass `-d` or `--debug` to enable debug logging on `stderr`.

## Keyboard Shortcuts

- `F5` / `Ctrl+R` — Update all sources
- `Ctrl+F` — Focus search bar (`Esc` to clear)
- `n` / `j` — Next unread article
- `p` / `k` — Previous unread article
- `m` — Toggle read/unread
- `o` — Open article link in browser
- `Ctrl+Q` — Quit application
