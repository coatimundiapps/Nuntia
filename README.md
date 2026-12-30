<img src="assets/icon.svg" width="64" height="64" alt="Nuntia icon">

# Nuntia

A modern IMAP/SMTP mail client for Deepin Linux, written in Python with Qt 5 (PyQt5).

![Nuntia main window](nuntia-main.png)

## Features

### Mail

- Multi-account IMAP/SMTP support with presets and logos for 12 providers: Gmail, iCloud, Fastmail, Zoho, Yahoo, NetEase 163, 126 and Yeah, Aliyun, Sina, 139 Mail and QQ Mail, plus a manual IMAP setup.
- Local SQLite cache for an instant start, with incremental sync that follows UIDVALIDITY and attachment lazy loading.
- New mail detection through IMAP IDLE when the server supports it, with a periodic sync as fallback.
- Conversation threading with chronological messages, per-message reply, clickable attachments and show/hide links. Message list with date sections, categories and coloured label pills.
- Composer with formatting tools, saved-contact completion, attachments, inline images, signatures, drafts, outbox with delayed send, and "Send later" state for each message.
- Message translation from the reader or the composer. The language is detected on the computer, with no network. Two services are supported: MyMemory (no key, 5,000 characters per day) and Microsoft Translator (Azure key). A message in another language shows a banner with a "Translate" button.
- Newsletter detection (from the `List-Unsubscribe` header or a link in the message), with a banner to unsubscribe. One-click unsubscribe, `mailto:` links and web links are supported.
- Full-text search over the local cache.
- Contacts with avatars from the official brand logo catalogue. Saved contact names show in the list, reply citations and search, and the composer suggests contacts. The contact editor opens from the reader.
- One-time password (OTP) detection.
- Automatic filters, labels and blocked senders list.
- Backup export and import of accounts, settings, signatures, contacts, labels and filters in a ZIP archive. Passwords stay in the system keyring and are not included.
- Local cache size in Settings, a button to clear the message cache, and a messages-per-page setting.

### Security

- Phishing detection with a local list of active phishing domains, updated weekly from GitHub, phish.co.za and the Phishing Army blocklist. The update can be started or stopped in Settings.
- Spam filter based on sender rules and message content.
- Remote images are blocked by default, with a banner to show them. Trackers and remote CSS backgrounds are also blocked.
- The mail editor sanitizes HTML: event attributes, `javascript:` links, scripts and SVG `onload` are neutralized, and the editor CSP is restricted.
- Links are opened only towards trusted hosts. External links and e-mail addresses open in a popup near the cursor.
- Passwords are stored in the system keyring (`python3-secretstorage`); without it, the app uses a private file with mode 0600.
- Automatic updates download only from GitHub.

### Interface

- Six themes: Light, Dark, Coati, Pro, Glass and Glass Dark. The Auto mode follows the desktop dark mode and accent colour through the appearance portal, with no restart.
- The Glass theme uses a blurred backdrop on Deepin KWin (X11) and falls back to an opaque readable veil without a compositor or on Treeland.
- System font family and a custom size option (9 to 22 px).
- Eight languages: English, French, German, Spanish, Portuguese, Japanese, Thai and Chinese.
- Deepin style switches, sliders and dialogs.
- System notifications through D-Bus (`org.freedesktop.Notifications`), including when another folder is open.

## Installation

### Debian package (Deepin / Debian based)

Build the package from the project folder:

```bash
bash build_deb.sh
sudo apt install ./coati-nuntia_1.5.2_amd64.deb
```

The package is built for `amd64`. It installs the app under `/opt/coati-nuntia` and adds the desktop entry and icon.

### From source

Requirements:

- Python 3.10 or newer
- PyQt5 and QtWebEngine for Python 3 (`python3-pyqt5`, `python3-pyqt5.qtwebengine`)
- Qt 5 libraries: `qtwayland5`, `libqt5svg5`, `libdtkgui5`
- Other packages: `python3-bs4`, `python3-pil`, `python3-requests`, `librsvg2-bin`, `libglib2.0-bin`, `libx11-6`, `xdg-utils`, `fonts-noto-color-emoji`, `pulseaudio-utils` or `alsa-utils`
- Recommended: `python3-secretstorage`, `dde-qt5integration`

On Debian or Deepin, install them with:

```bash
sudo apt install python3-pyqt5 python3-pyqt5.qtwebengine qtwayland5 libqt5svg5 \
  libdtkgui5 python3-bs4 python3-pil python3-requests librsvg2-bin \
  libglib2.0-bin libx11-6 xdg-utils fonts-noto-color-emoji pulseaudio-utils
```

Then run the app from the project folder:

```bash
python3 nuntia.py
```

## Development

Run the test suite (103 tests):

```bash
python3 -m unittest discover -s tests -q
```

Check that every string used in the code exists in the eight language files:

```bash
python3 tools/check_i18n.py --quiet
```

Build the Debian package (reads the version from `modules/appcore.py`):

```bash
bash build_deb.sh
```

### Project layout

- `nuntia.py` — main window (`MailWindow`) and application entry point.
- `modules/` — application code:
  - `pages/` — inbox and reader, settings, contacts, filters, outbox, about, dialogs.
  - `controllers/` — navigation, accounts, mail actions, settings, sync, labels, keyboard shortcuts and drag and drop.
  - `store.py`, `mail_sync.py`, `composer.py`, `accounts.py`, `contacts.py` — cache, IMAP/SMTP sync, composing, accounts and contacts.
  - `theme.py`, `css/`, `deepin_theme.py` — themes, stylesheet and desktop integration.
  - `webview.py` — QtWebEngine reader and editor.
  - `phishing_detector.py`, `phishing_updater.py`, `spam_filter.py`, `tracker_detector.py`, `newsletter_detector.py` — mail safety and detection.
  - `translator.py` — language detection and translation services.
  - `locales/` — translation files for the eight languages.
  - `changelog.py` — release notes shown inside the app.
- `icons/` — application icons and provider logos.
- `assets/` — README assets.
- `tests/` — unit tests.
- `tools/` — translation checks and diagnostics.
- `debian/` — Debian packaging files.

## Links

- Homepage: https://coatimundi.app/nuntia
- Source code: https://github.com/ZengDevapps/nuntia
- Changelog: [CHANGELOG.md](CHANGELOG.md)

## License

Nuntia is free software, released under the GNU General Public License version 3 or later (GPL-3.0+). See `debian/copyright` for details.
