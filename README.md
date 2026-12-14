# Memos for YunoHost

[![Integration level](https://dash.yunohost.org/integration/memos.svg)](https://dash.yunohost.org/appci/app/memos) ![Working status](https://ci-apps.yunohost.org/ci/badges/memos.status.svg) ![Maintenance status](https://ci-apps.yunohost.org/ci/badges/memos.maintain.svg)

[![Install Memos with YunoHost](https://install-app.yunohost.org/install-with-yunohost.svg)](https://install-app.yunohost.org/?app=memos)

> *This package allows you to install Memos quickly and simply on a YunoHost server.
If you don't have YunoHost, please consult [the guide](https://yunohost.org/install) to learn how to install it.*

## Overview

Memos is an open-source, self-hosted note-taking tool built for quick capture: Markdown notes, tags, attachments, and a timeline feed, stored in a local SQLite database.

**Shipped version:** 26.11.3

## Installation notes

- Memos is installed at the **root of a domain** (no sub-path support).
- Memos has its own accounts. The **first account created becomes the administrator**.
- Architectures: amd64, arm64, armhf (upstream's pre-built static binaries are used, nothing is compiled on the server).

## Install from the command line

```bash
yunohost app install https://github.com/YOUR_USERNAME/memos_ynh
```

## Links

* Upstream project: <https://github.com/usememos/memos>
* Upstream documentation: <https://usememos.com/docs>
* Report a bug in this package: open an issue on this repository
