# SorivaGuard

**A practical Android call-screening app built around your own rules.** SorivaGuard lets you decide which incoming calls should be allowed or blocked, directly on your device.

[Download the latest available release](https://github.com/BARYOPRO/SorivaGuard/releases/latest) · [View all releases](https://github.com/BARYOPRO/SorivaGuard/releases)

## Features

- Create, edit, search, enable, and disable rules for full phone numbers or number prefixes.
- Give allow rules priority over block rules.
- Optionally screen unknown callers, numbers outside contacts and allow rules, or international numbers (excluding Iran’s +98 country code).
- Maintain a separate list of important numbers and choose whether they bypass smart filters.
- Review call events that Android actually sends to the screening service, with the decision reason and optional contact name.
- Download a public GitHub release through the in-app updater. SorivaGuard displays release details and download progress; Android handles the final installation and asks for confirmation.
- Keep rules and history locally. Call decisions do not depend on an account, a network connection, or the React Native interface.

## Installation

SorivaGuard requires Android 10 or later and must be selected in Android as the call-screening app. It does not replace your regular phone dialer. The operating system controls whether particular calls are delivered to the screening service, and device manufacturers or carriers may affect behavior.

The SorivaGuard 1.0.0 package identity is new. It installs separately and does not overwrite an app installed with a different application ID. Existing GitHub releases are being retained; their historical APKs are unchanged.

## Privacy and limitations

Rules, settings, and history remain in the app’s private device storage. Contact names are looked up locally and require the optional Android contacts permission. SorivaGuard does not claim to identify every unknown caller or screen calls from messaging apps. Some calls may not be provided to Android’s screening service.

## Project and support

The application is built by **Ehsan Farzian**. This repository contains product information and official release downloads; application source code and signing material are not published here.

## Copyright

Copyright © 2026 Ehsan Farzian. All rights reserved. SorivaGuard and its original branding are attributed to Ehsan Farzian. Third-party components retain their respective licenses.
