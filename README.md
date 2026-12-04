# ZbxView connect

Zabbix frontend module that connects the **ZbxView / Zabbix mobile app** to a
server with a QR code — no typing of URLs and tokens on a phone, no MDM needed.

*User settings → Mobile connect* creates an API token for the signed-in
user and shows it as a QR code. In the app: **Add server → Scan QR code**,
check the summary, **Add server**. Done.

## Requirements

- Zabbix **6.4 – 8.0** (module manifest v2). Tested on 7.0.
- The user's role must allow **Manage API tokens** (the menu entry is hidden
  otherwise) and **API access** (the page warns when it is off).
- App version **0.47.0** or newer.

## Install

```bash
cp -r Zabbix-UI-Modules-ZbxView-connect /usr/share/zabbix/modules/
chown -R apache:apache /usr/share/zabbix/modules/Zabbix-UI-Modules-ZbxView-connect   # www-data on Debian/Ubuntu
```

*Administration → General → Modules → Scan directory*, enable **ZbxView
connect**. Or through the API:

```json
module.create  {"id": "zbxviewconnect", "relative_path": "modules/Zabbix-UI-Modules-ZbxView-connect", "status": 1}
```

## What the page does

- **First open**: the QR code for the first device appears right away - no
  questions. In the app: *Add server → Scan QR code*.
- **Your devices**: every phone has its own token (`ZbxView · <device>`,
  never expires, listed under *User settings → API tokens*). Per device:
  **New QR code** (that phone scans again, others are not affected) and
  **Remove** (that phone loses access). **Add another device** pairs one more
  phone or tablet, with an optional name.
- The code hides itself after 5 minutes (or with *Hide now*). While it is on
  screen the page watches for the phone; as soon as the app has signed in
  with the token the code goes and the device appears in the list. A code
  nobody scanned in time is **dropped again** (also when the page is closed
  or on the next open), so a device is only ever listed once a phone really
  paired. *New QR code* keeps the old token working until the phone has
  scanned the new one.

- **Push notifications** (optional): the admin enters the organisation's own
  Firebase project (the Android client of google-services.json) in *Mobile
  configuration*; the code hands it to the app and the phone turns push on
  after the scan. Zabbix side: the relay + "ZbxView Push" media type + action,
  see https://radekpavlik.github.io/zbxview/#push.
- **Displays** (optional): a switch in *Mobile configuration* puts `dsp=1` in
  the code and the app (0.53+) shows a Displays key in its header - the
  signage displays of the ZbxView MDM module. Off sends `dsp=0`.

## Configuration (admin, once)

Module `config` (manifest defaults, changeable with `module.update`; a key
left empty in Zabbix falls back to manifest.json).


| Key | Default | Meaning |
|---|---|---|
| `url` | *empty* = the browser's address | URL the **phone** reaches Zabbix at (relay / Cloudflare) |
| `name` | *empty* = frontend server name | Server label in the app |
| `self_signed` | `auto` | `auto`: pin the certificate when this server does not trust it; `1`: always pin; `0`: never |

```json
module.update {"moduleid": "<id>", "config": {"url": "https://zabbix.example.com", "name": "Production", "self_signed": "auto"}}
```

## Client certificate (mTLS) in the code

For servers behind a gateway that requires a client certificate (e.g.
Cloudflare mTLS), the module can hand one **shared** certificate to the app
during pairing. Set it once as a super admin in **Administration → Mobile configuration**: choose the .p12/.pfx or .pem file, its password and the
hosts it is sent to, then *Check and save certificate*. The page refuses an
unusable certificate (RSA key, wrong password, key not matching) and shows
the stored one's file, key curve, CN, validity and hosts. The same page sets
the server address, name and server-certificate handling, and previews the
codes users will scan.

From the command line instead:

```bash
php tools/set_client_cert.php https://zabbix.example.com <admin token file> client.p12 <password> zabbix.example.com
php tools/set_client_cert.php https://zabbix.example.com <admin token file> --remove
```

The tool checks the certificate first and keeps the other config keys
(`client_cert` = PEM with certificate and key, or base64 of a PKCS#12 bundle;
`client_cert_password`; `client_cert_hosts` = comma-separated hosts it is sent
to, empty = the server's host).

- **EC keys only** (e.g. P-256). Certificate and key then make ~1.1 kB of
  link; an RSA key does not fit and the page says so.
- Such a link is too big for one readable QR code (125x125 modules failed
  scan tests), so the page shows it as **3 codes in turn**, one per second,
  each 77x77 modules (read 20/20 in noisy-camera tests at 425 px). The app
  (0.49.0+) collects them in any order, shows "Scanned 1 of 3", reassembles
  the link and saves the certificate like an imported one.
- Without a configured certificate nothing changes: one plain code.
- *Mobile connect* says under the code whether it carries the certificate
  (CN and expiry), or that none is set / the stored one is unusable.
- The hosts are host names; an address typed there
  (`https://zabbix.example.com/...`) is reduced to its host (since 1.7.3).

Part format: `ZBXV1:<id>:<index>/<count>:<chunk>`; the chunks in index order
are the `zbxview://add` link. Link parameters `cc` / `ck` = base64url (no
padding) of the certificate DER / PKCS#8 key DER, `ch` = hosts.

## QR format

```
zbxview://add?url=<https://host/path>&name=<label>&auth=token&token=<api token>&self_signed=0|1&dsp=0|1[&tid=<tokenid>][&pin=<sha256 hex>][&fk=..&fa=..&fs=..&fp=..][&cc=..&ck=..&ch=..]
```

URL-encoded (RFC 3986). `auth=password&user=<name>` is also understood by the
app (the user then types the password); a password is never put in a code.

## Development

`tools/check_create.php <frontend url> <token file> [config url]` runs the
pairing flow against a live Zabbix (as the token's user): first pairing,
reload, pair again; checks the links and the certificate pin, then deletes
the tokens it made. `tools/render_page.php [lang]` renders the page body
for a look outside a logged-in browser.

## License

Copyright (C) 2026 Radek Pavlík.

This module runs inside the Zabbix frontend and builds on its classes, so it is
licensed like Zabbix itself: **GNU Affero General Public License v3** (see
[LICENSE](LICENSE)). You may use, modify and share it under the AGPL terms.

The ZbxView mobile app this module connects to is a separate, proprietary
product (© Radek Pavlík, all rights reserved) - it talks to Zabbix only through
the public API and is not covered by this license.

"Zabbix" is a trademark of Zabbix SIA; this module is not affiliated with or
endorsed by Zabbix SIA.
