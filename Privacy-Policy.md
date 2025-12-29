# Privacy Policy

**Last Updated: December 29, 2024**

## Overview

Sappho is a self-hosted audiobook player. This policy explains how the app handles your data.

## Data We Do NOT Collect

The Sappho app does **not**:

- Collect analytics or usage data
- Track your location
- Access contacts, camera, or microphone
- Send data to third-party services
- Include advertising or tracking SDKs
- Store data on our servers

## Data Stored on Your Device

The app stores the following locally using encrypted storage:

| Data | Purpose |
|------|---------|
| Server URL | Connect to your server |
| Auth Token | Authenticate requests |
| Username | Display in app |
| Cached Content | Offline access |

This data never leaves your device except to communicate with your own server.

## Self-Hosted Architecture

Sappho works with a server **you control**:

- Your audiobook library is on your server
- Your listening progress syncs to your server
- Your credentials are managed by your server
- All data remains under your control

The app developers have **no access** to your server, audiobooks, or listening data.

## Network Communications

The app only communicates with the server URL you provide. We recommend using HTTPS for secure communication.

## Data Deletion

Delete locally stored data by:

1. Logging out (clears auth data)
2. Clearing app data in device settings
3. Uninstalling the app

Server data is managed through your server administration.

## Children's Privacy

The app does not collect personal information. User accounts are managed by server operators.

## Open Source

Verify our privacy practices by reviewing the source code:

- **Mobile App**: [github.com/mondominator/sapphoapp](https://github.com/mondominator/sapphoapp)
- **Server**: [github.com/mondominator/sappho](https://github.com/mondominator/sappho)

## Changes

Updates to this policy will be reflected in the "Last Updated" date.

## Contact

Questions? Open an issue on [GitHub](https://github.com/mondominator/sapphoapp/issues).
