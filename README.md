<h1 align="center">desktop-pilot</h1>

<p align="center">Python automation for the WeChat 4.x Windows desktop client (not the web version), packaged as <code>wechatauto</code>.</p>

<p align="center"><img src="https://img.shields.io/github/stars/amroalkilani/desktop-pilot?style=social" alt="GitHub stars"> <img src="https://img.shields.io/github/last-commit/amroalkilani/desktop-pilot" alt="Last commit"> <img src="https://img.shields.io/github/issues/amroalkilani/desktop-pilot" alt="Open issues"> <img src="https://img.shields.io/github/languages/top/amroalkilani/desktop-pilot" alt="Top language"></p>

`desktop-pilot` is a mirror of [fanyuantaier/wechatauto-replica](https://github.com/fanyuantaier/wechatauto-replica), a wxauto-compatible toolkit for WeChat 4.x on Windows. It reads messages from the local encrypted databases, listens for new messages, downloads media, reads Moments, and sends messages by driving the running client.

## Table of Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The package automates the **WeChat 4.x Windows desktop client**. It works against the local client only:

- Messages are read by decrypting the local SQLCipher 4 databases (`wechatauto/db.py`).
- Sending uses a UI Automation (UIA) plus OCR hybrid driver that falls back between engines.

The project exists because the classic wxauto depends on the UI Automation tree, which WeChat 4.x does not expose for its self-drawn rendering.

## Features

| Capability | Status | Notes |
|---|---|---|
| Read messages | Verified | Local SQLCipher 4 database decryption |
| Real-time listening | Verified | `Listener` polls incrementally, with per-chat worker threads |
| Full history export | Verified | JSON or SQLite |
| Media download | Verified | Images (AES v2), SILK voice, and files via `MediaDownloader` |
| Moments (朋友圈) read | Verified | Direct `sns.db` reads |
| Multi-account | Verified | `list_accounts()` and the `account=` parameter |
| Send text, file, image, reply, @member | Verified | UIA first, with coordinate and OCR fallback |
| Voice call and Poke (拍一拍) | Verified | UIA buttons and OCR menus |
| Moments like and comment | Implemented | Uses UIA controls through the client UI |
| Contact labels and forwarding | Implemented | Partially verified; see the upstream guide |
| Read-back gate before Enter | Verified | `WxParam.SEND_CONTENT_RATIO` and `WxParam.ENABLE_OCR` |
| Command-line interface | Available | `wechatauto` subcommands in Chinese or English |

## Quick start / Installation

### Requirements

- Windows 10 or 11
- Python 3.9 or newer (verified on 3.12)
- WeChat 4.1.12 or newer, logged in on the same machine

### Install

Run these from the repository root:

```bash
pip install -e .
# extra dependencies for the OCR sending path:
pip install winsdk pypinyin
```

The full bilingual usage guide is in [GUIDE.md](GUIDE.md).

## Usage

### Command line

After installation, the `wechatauto` command is available. Running it with no arguments starts a health check and a numbered menu.

```bash
wechatauto                          # health check, then interactive menu
wechatauto doctor                   # account, DB keys, image key, UIA tree
wechatauto sessions                 # session list
wechatauto messages 文件传输助手     # recent messages (--type image, --json)
wechatauto export 文件传输助手       # dump to a UTF-8 text file
wechatauto images GroupName --out D:\img
wechatauto send "hello" --to 文件传输助手 --verify
wechatauto listen GroupName         # print new messages until Ctrl+C
wechatauto moments --me
```

Subcommands also accept Chinese names: `消息`, `导出`, `图片`, `发`, `听`, and `体检`. Only `--original` drives the real client, and it moves your WeChat window.

### Read messages (Python)

```python
from wechatauto import WeChatDB

db = WeChatDB()  # auto-detects the account and data directory

info = db.get_self_info()
for s in db.get_sessions(limit=10):
    print(db.get_nickname(s["username"]), s["unread"])

for m in db.get_messages("filehelper", limit=10):
    print(m["create_time"], m["sender_id"], m["type"], m["content"])
```

### Send a message (Python)

```python
from wechatauto.guia import quick_send, quick_send_file

quick_send("Hello", "filehelper", verify=True)   # verify reads back from the DB
quick_send_file(r"D:\report.pdf", "filehelper")
```

### Listen for new messages (Python)

```python
from wechatauto import WeChatDB
from wechatauto.db import Listener

db = WeChatDB()
lst = Listener(db, interval=1.0)
lst.add_listener("filehelper", lambda msg, lst: print("new:", msg["content"]))
lst.start()
# ... your code ...
lst.stop()
```

Callbacks run on a worker thread per chat. Messages within one chat are processed in order, and slow callbacks do not block the poller.

### Media and Moments (Python)

```python
from wechatauto import WeChatDB, MediaDownloader, MomentDB

db = WeChatDB()
md = MediaDownloader(db)
md.detect_image_key()   # scans process memory for the image AES key

moments = MomentDB(db)
for feed in moments.get_moments(limit=10):
    print(feed["nickname"], feed["text"])
```

A runnable download demo is available:

```bash
python -m wechatauto.demo_moments_download 10 --out D:\moments
```

## Configuration

The upstream README documents no separate configuration file. Behavior is controlled through the `WxParam` class in `wechatauto/param.py`, which the upstream README references for `SEND_CONTENT_RATIO` (0.6) and `ENABLE_OCR` (on). The chatbot example has its own `examples/chatbot/config.example.json`.

## Project structure

```text
desktop-pilot/
├── wechatauto/          # main package
│   ├── db.py            # database reading and Listener
│   ├── media.py         # media download
│   ├── moment.py        # Moments
│   ├── sender.py        # message sending
│   ├── uia_driver.py    # UI Automation driver
│   ├── cli.py           # command-line interface
│   ├── ui/              # window and control wrappers
│   ├── msgs/            # message type models
│   └── utils/           # helpers
├── examples/chatbot/    # example chatbot project
├── tests/               # unit-style test modules
├── tools/               # diagnostic and manual test scripts
├── docs/                # technical documentation and demo GIF
├── GUIDE.md             # bilingual usage guide
└── pyproject.toml       # package metadata
```

## Development

Clone the repository and install it in editable mode:

```bash
git clone https://github.com/amroalkilani/desktop-pilot.git
cd desktop-pilot
pip install -e .
pip install winsdk pypinyin
```

Test modules are in `tests/`, and diagnostic scripts are in `tools/` (for example `tools/selftest.py`). Several tests exercise live WeChat behavior, so run them only on a machine where WeChat 4.x is logged in.

The `wechatauto/bin/` directory contains a `build.cmd` script and C sources for the bundled `silkdec.exe` SILK decoder. The upstream README does not document how to rebuild it, so see `wechatauto/bin/README.md` before changing it.

## Contributing

1. Fork the repository on GitHub.
2. Create a branch and make your change:

```bash
git checkout -b my-change
```

3. Commit and push:

```bash
git commit -am "Describe your change"
git push origin my-change
```

4. Open a pull request against `amroalkilani/desktop-pilot`.

Please keep changes to the public API consistent with the documented examples above.

## License

This project is licensed under the terms in the [LICENSE](LICENSE) file. See also [NOTICE](NOTICE).

## Provenance and credits

This repository mirrors [fanyuantaier/wechatauto-replica](https://github.com/fanyuantaier/wechatauto-replica), a Python WeChat 4.x Windows automation project. The original work, including the wxauto-compatible API and the database and UIA techniques, belongs to its author and contributors. The git history in this repository has been re-authored to this owner, so commit history here does not reflect the upstream authorship.

The upstream author has noted limited time for maintenance, so issues may be slow to receive responses.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/amroalkilani/desktop-pilot"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="amroalkilani/desktop-pilot star, fork and clone history" src="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/amroalkilani/desktop-pilot"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="amroalkilani/desktop-pilot sponsor" src="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/amroalkilani/desktop-pilot/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
