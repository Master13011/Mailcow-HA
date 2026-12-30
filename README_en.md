**EN** · [FR](https://github.com/Master13011/Mailcow-HA/blob/main/README.md)

# 📬 Mailcow for Home Assistant

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Master13011&repository=Mailcow-HA&category=integration)
[![GitHub release](https://img.shields.io/github/v/release/Master13011/Mailcow-HA)](https://github.com/Master13011/Mailcow-HA/releases)
![Home Assistant](https://img.shields.io/badge/Home--Assistant-2026.11.0+-blue?logo=home-assistant)
![Custom Component](https://img.shields.io/badge/Custom%20Component-yes-orange)
![GPL v3 License](https://img.shields.io/badge/License-GPL--3.0-green)

A Home Assistant integration that monitors your [Mailcow](https://mailcow.email/) (`mailcow-dockerized`) server through its API: version, mailboxes, domains, disk usage, Docker container status, and update availability.

## ✨ At a glance

- 📊 **5 sensors**: version, number of mailboxes, number of domains, `vmail` disk usage (in %), and container status.
- 🔔 **Update entity**: tells you when a new version of Mailcow is released (informational only; installation remains manual).
- 🐳 **Container health at a glance**: `All Running` or `Issues Detected`, with details for each container available as attributes.
- 🔐 **Read-only API key**: read access is all that is required.
- 🔒 **Self-signed certificates supported**: TLS verification can be disabled.
- 🌙 **Night-time pause (optional)**: suspends checks between 11:00 PM and 5:00 AM.
- ⏱️ **Configurable polling interval**: from 1 minute to 24 hours (10 minutes by default).
- 🖥️ **Multiple servers**: add as many Mailcow servers as you like, each with its own device.
- 🔁 **Guided re-authentication**: if the API key is revoked, Home Assistant prompts you to enter a new one.
- 🌍 **French and English interface**: configuration and error messages, as well as entity names, are translated.
- ⚙️ **No YAML required**: everything is configured through the Home Assistant UI.

> ⚠️ **Known limitations**
> - The update entity is **informational only**: it does not install anything.
> - Night-time pause hours (11:00 PM → 5:00 AM) cannot be changed.
> - The server URL cannot be edited after setup: remove the integration and add it again.
> - If any of the 5 requests sent to Mailcow fails, all entities become `unavailable` until the next successful check.
> - The latest Mailcow version is read from the public GitHub API at most once every 6 hours: a new release may therefore appear with a slight delay.

## Table of contents

- [Installation](#installation)
- [Preparing Mailcow](#preparing-mailcow)
- [Configuration](#configuration)
- [Created entities](#created-entities)
- [Automations](#automations)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
- [Bugs](#bugs)
- [Development](#development)

## Installation

> Requires Home Assistant **2026.11.0** or later (Python **3.14.2+**).

The integration is available through HACS (Home Assistant Community Store).

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Master13011&repository=Mailcow-HA&category=integration)

<details>
    <summary>Click here to view the detailed instructions</summary>
    <ol>
        <li>Install the integration</li>
        <ul>
            <li>
                <u>Via HACS</u><br />
                <ol>
                    <li>Click the badge above (it opens the repository page directly in HACS), or open HACS manually and go to Integrations.</li>
                    <li>Search for "Mailcow HA Custom" if you did not use the badge.</li>
                    <li>Click the result, then click "Download".</li>
                </ol>
                If the integration does not appear in the search results: open the three-dot menu in the top-right corner, select "Custom repositories", and add <code>https://github.com/Master13011/Mailcow-HA</code> with the category set to "Integration".
            </li>
            <li>
                <u>Manual installation</u><br />
                Download the <a href="https://github.com/Master13011/Mailcow-HA/releases">latest release</a> as a ZIP file and copy the <code>mailcow_ha_custom</code> folder into the <code>custom_components</code> directory of your Home Assistant installation.
            </li>
        </ul>
        <li>Restart Home Assistant so that it loads the integration.</li>
        <li>Go to 'Settings > Devices & services' and click the blue '+ Add Integration' button. Search for 'Mailcow' and select it.</li>
    </ol>
</details>

## Preparing Mailcow

From the Mailcow administration interface (`https://mail.yourdomain.com/admin`), **enable the API** and create an API key. **Read-only** access is sufficient: the integration only sends `GET` requests.

![Enable the API in Mailcow](https://github.com/user-attachments/assets/8ecac93c-2acd-457d-8170-57b99ddb9257)

The API documentation for your instance is available at: `https://mail.yourdomain.com/api/#/`

<details>
<summary>🔎 Requests made by the integration</summary>

During each check, the integration sends 5 requests in parallel (using the `X-API-Key` header, with a 15-second timeout):

| Request | Used for |
| --- | --- |
| `GET /api/v1/get/status/version` | **Version** sensor |
| `GET /api/v1/get/mailbox/all` | **Mailboxes** sensor (number of items) |
| `GET /api/v1/get/domain/all` | **Domains** sensor (number of items) |
| `GET /api/v1/get/status/vmail` | **Vmail usage** sensor |
| `GET /api/v1/get/status/containers` | **Containers** sensor |

The latest released version of Mailcow is fetched separately from GitHub (`mailcow/mailcow-dockerized`), at most once every 6 hours (retried after 15 minutes if the request fails).

</details>

> 💡 If Home Assistant displays "Invalid API key or insufficient permissions" even though the key is correct, check the Mailcow API settings and make sure that Home Assistant's IP address is allowed to use the API.

## Configuration

1. Go to **Settings > Devices & services**.
2. Click **+ Add Integration** and search for **Mailcow**.
3. Fill in the following fields:

| Field | Description | Default |
| --- | --- | --- |
| Mailcow URL | Address of your server, for example `mail.example.com`. `https://` is added if needed, and the trailing `/` is removed. | |
| API key | The key created in the administration interface. | |
| Verify TLS certificate | Disable this only if you use a self-signed certificate. | enabled |
| Disable checks at night | Pauses checks between 11:00 PM and 5:00 AM (Home Assistant's local time). These hours cannot be changed. | disabled |
| Scan interval (minutes) | How often Mailcow is queried, from 1 to 1440 minutes. | 10 |

When you submit the form, the integration tests the connection and the API key. Possible errors are explained in plain language: invalid URL, connection failure, invalid API key or insufficient permissions, and unverifiable TLS certificate.

<img width="408" height="448" alt="image" src="https://github.com/user-attachments/assets/bcb4b8b6-cdb6-49c3-8ce9-4866c8b20b44" />

> 💡 **Changing settings later**
> - **Night-time pause and interval**: Settings > Devices & services > Mailcow > **Configure**. The integration reloads automatically.
> - **API key and TLS verification**: '...' > **Reconfigure**.
> - **Server URL**: it cannot be changed. Remove the integration and add it again.

> 🌙 When the night-time pause is enabled, the very first check (at Home Assistant startup or integration reload) always runs, even at night. During the night, sensors retain their last values.

## Created entities

Everything is grouped under a **Mailcow (your-server)** device, which displays the Mailcow version and a link to the administration interface. Exact entity IDs depend on your server: check them under **Developer Tools > States**.

### 📊 Sensors (`sensor`)

| Entity | State | Attributes |
| --- | --- | --- |
| **Version** | Installed version (for example `2025-03a`) | |
| **Mailboxes** | Number of mailboxes | |
| **Domains** | Number of domains | |
| **Vmail usage** | Percentage of disk space used (`%`) | `status`, `disk`, `used`, `total` |
| **Containers** | `All Running`, `Issues Detected`, `No Data`, or `N/A` | One attribute per container, including its information (such as `state`) |

- **Containers**: `All Running` when all containers are `running`; `Issues Detected` when at least one is not; `No Data` when Mailcow returns no containers; and `N/A` when the response is unexpected.
- **Vmail usage**: this sensor feeds Home Assistant's long-term statistics.

### 🔔 Update (`update`)

| Entity | Description |
| --- | --- |
| **Update** | Compares the installed version with the latest version published on GitHub. Its state is `on` when a newer version is available, with a link to the release notes. **Informational only**: the update must be installed on your server. |

Mailcow versions are dates (for example `2025-03a`, `2025-12b`): the comparison takes the revision letter into account.

## Automations

Here are a few examples of automations you can create with the entities provided (adapt the entity IDs to match your installation).

<details>
<summary>🔔 Example: notify when a Mailcow update is available</summary>

```yaml
automation:
  - alias: "Mailcow - update available"
    triggers:
      - trigger: state
        entity_id: update.mailcow_mail_example_com_update
        to: "on"
    actions:
      - action: notify.mobile_app_my_phone
        data:
          title: "📬 Mailcow"
          message: >-
            A new version is available:
            {{ state_attr('update.mailcow_mail_example_com_update', 'latest_version') }}
            (installed: {{ state_attr('update.mailcow_mail_example_com_update', 'installed_version') }}).
