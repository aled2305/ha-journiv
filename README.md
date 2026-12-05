# Journiv for Home Assistant

![Journiv](custom_components/journiv/brand/icon.png)

Monitor your [Journiv](https://www.journiv.com) account and selected journals in Home Assistant.

## Features

- Choose which journals Home Assistant imports during setup and change the selection later.
- Create an account overview device using your Journiv profile name.
- Create a separate device for each selected journal.
- Reuse refresh tokens so routine reloads do not repeatedly sign in to Journiv.
- Update statistics every five minutes.

### Account entities

- Current and longest writing streak
- Total entries and total words
- Average words per entry
- Last entry date
- Current mood logging streak and days logged
- Last mood log date
- Mood logs and most frequent mood over the last 30 days

### Journal entities

- Entry count
- Total words
- Last entry date and time
- Favorite status
- Archived status

## Installation

### Home Assistant Marketplace

Journiv is available in the default Home Assistant Marketplace catalog.

[![Open Journiv in the Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=aled2305&repository=ha-journiv&category=integration)

1. Open **Settings** > **Marketplace** and search for **Journiv**.
2. Open the **Journiv** listing and select **Install**.
3. Restart Home Assistant if prompted. If the integration setup does not open automatically, go to **Settings** > **Devices & services** > **Add integration** and select **Journiv**.

Available updates appear under **Settings** > **Updates**.

### Manual installation

Copy `custom_components/journiv` into the `custom_components` directory in your Home Assistant configuration directory, then restart Home Assistant.

## Configuration

In Home Assistant, go to **Settings** > **Devices & services** > **Add integration** and search for **Journiv**. Enter the full URL of your Journiv server and your account credentials, then select the journals you want to monitor.

The integration communicates directly with the Journiv server URL you provide. Use HTTPS whenever possible; HTTP sends account credentials and authentication tokens without transport encryption.

When Journiv provides a refresh token, the integration stores that token instead of retaining the account password. If the token expires or is revoked, Home Assistant starts a reauthentication flow so you can enter updated credentials.

## Requirements

- Home Assistant 2026.11.0 or newer
- A reachable Journiv server and account

## Support

Report problems through [GitHub Issues](https://github.com/aled2305/ha-journiv/issues). Include the Home Assistant and Journiv versions, relevant logs with sensitive values removed, and the steps needed to reproduce the problem.

## Development

Install the test dependency and run the test suite:

```bash
python -m pip install -r requirements_test.txt
pytest
```

## License

This project is licensed under the Apache License 2.0.
