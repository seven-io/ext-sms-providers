<p align="center">
  <img src="https://www.seven.io/wp-content/uploads/Logo.svg" width="250" alt="seven logo" />
</p>

<h1 align="center">seven SMS for EspoCRM</h1>

<p align="center">
  Seven, alongside seven other providers, as an installable SMS provider extension for <a href="https://www.espocrm.com/">EspoCRM</a>.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-teal.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/EspoCRM-7%20|%208-blue" alt="EspoCRM 7 | 8" />
  <img src="https://img.shields.io/badge/PHP-7.4%2B-purple" alt="PHP 7.4+" />
  <img src="https://img.shields.io/badge/Node.js-build-brightgreen" alt="Node.js for builds" />
</p>

> Built on top of [EspoCRM's `ext-sms-providers`](https://github.com/espocrm/ext-sms-providers) extension framework. seven (sms77) is one of several supported providers; configuration of other providers is available in the same install.

---

## Features

- **Drop-in SMS Provider** - Pick *sms77* under **Administration > SMS**
- **2FA & Workflow SMS** - Use the EspoCRM SMS subsystem for two-factor authentication or automation flows
- **Multi-Provider Support** - Twilio, Spryng, sms77 (seven), smstools, [SerwerSms](https://dev.serwersms.pl/en/https-api-v2/introduction), [Verimor](https://verimor.com.tr), [GatewayAPI](https://gatewayapi.com)

## Prerequisites

- [EspoCRM](https://www.espocrm.com/) 7 or 8
- A [seven account](https://www.seven.io/) with API key ([How to get your API key](https://help.seven.io/en/developer/where-do-i-find-my-api-key))

## Installation

1. Install the prebuilt extension via **Administration > Extensions** (or from a `.zip` produced by the build below).
2. Open **Administration > SMS**, pick *sms77* as the SMS provider and (optionally) set a *From Number*.
3. Go to **Administration > Integrations > sms77** and paste your seven API key.

## Building from source

The repo provides a node-based build pipeline that bootstraps a full EspoCRM dev instance with the extension installed.

### 1. Configure

Copy the default config and edit it:

```bash
cp config-default.json config.json
```

| Parameter | Description |
|-----------|-------------|
| `espocrm.repository` | EspoCRM repo to fetch from |
| `espocrm.branch` | Branch to fetch (default `stable`) - can also be a version like `5.9.2` |
| `database` | Dev database credentials |
| `install.siteUrl` | Site URL for the dev instance |
| `install.defaultOwner` / `install.defaultGroup` | Webserver UID/GID |

You can additionally drop a `config.php` in the repo root to override EspoCRM config after installation:

```php
<?php
return [
    'useCacheInDeveloperMode' => true,
];
```

### 2. Install build deps

```bash
npm install
```

### 3. Build commands

| Command | Effect |
|---------|--------|
| `node build --all` | Download, build and install EspoCRM, then install the extension |
| `node build --copy` | Copy `src/` into the running dev instance |
| `node build --extension` | Build a distributable `.zip` into `build/` |

The dev instance lands in `site/`. Default credentials: **admin / 1**.

### Suggested IDE ignore paths

- `build`
- `site/build`
- `site/custom/Espo/Modules/SmsProviders`
- `site/tests/unit/Espo/Modules/SmsProviders`
- `site/tests/integration/Espo/Modules/SmsProviders`

## Support

Need help? Feel free to [contact us](https://www.seven.io/en/company/contact/) or [open an issue](https://github.com/seven-io/ext-sms-providers/issues).

## License

[MIT](LICENSE)
