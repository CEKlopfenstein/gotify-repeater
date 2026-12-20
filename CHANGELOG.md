## 2026.15.1
- Version Bump for Gotify 3.2.0

## 2026.14.3
- Version Bump for Gotify 3.1.0

## 2026.13.3
- The below changes are all related to changes in 3.0.0
- API and UI no longer use headers to pass the client token. Cookies are now used.
- Removed wrapper HTML which previously existed only to take a value stored in LocalStorage and pass it back as a header value.
- Client names are now "unique" on creation.
- When a client for the plugin is replace it is renamed and a experation timer is placed on it.

## 2026.12.2
- Version Bump to ensure compatibility with 3.0.0

## 2026.11.1
- Version Bump to ensure compatibility with 2.9.1

## 2026.10.2
- Version Bump to ensure compatibility with 2.9.0

## 2026.9.1
- Version Bump to ensure compatibility with 2.8.0

## 2025.8.1
- Version Bump to ensure compatibility with 2.7.3

## 2025.7.1
- Version Bump to ensure compatibility with 2.7.2

## 2025.6.1
- Version Bump to ensure compatibility with 2.6.3

## 2024.5.1
- Version Bump to ensure compatibility with 2.6.1

## 2024.4.2
- Delay between attempted connections on enable now progressively increases.
    - Done to correct issue where it fails on a slow starting container. (Exceeded 10 seconds)
    - Got to love power outages causing frequent reboots for finding this issue.
- Rebuilt plugin for Gotify 2.6.1


## 2024.3.2
Version Number Bump to rebuild for Gotify 2.5.0.

## 2024.2.36
Improvements in automated build pipeline. Refactoring and Bugfixes. With a sprinkling of new features and functionality.

### General Improvements
- Modified method of setting version number. Now provided at compile time through ldflags
- Built and tested basic Release Generation Pipelines for both Prereleases and Proper releases.
- Discord Webhooks how hidden unless hovered over.
- Refactored internal package names for clarity.
- Version of the change log is now present within the Plugin Info Page.
    - Limited to changes since last non prerelease. (Contents of MAJOR_CHANGELOG.md in repo)
- Updated README.md
  - Removed certain planned features.

### Bug Fixes
- Added block to prevent spamming out transmittions that include blank titles and messages.
- Corrected reconnect protocal to function as expected.
    - Broken connections will not be reestablished until 1 second after connection was lost.

### New Features
- Added ability to have transmit counts.
    - Updated within the GUI once every 5 seconds currently.
- Logs for the plugin spesifically are now visible within the UI.
    - Refreshes every 5 seconds
- Implemented New Relay Transmitters.
    - Discord Advance
        - Makes use of Embed elements in Discord messages.
        - Currently provides limited benefit over normal Discord Transmitter.
    - Pushbullet

## 2024.2.28
### Changes:
- Modified method of setting version number. Now provided at compile time through ldflags
- Built and tested basic Release Generation Pipelines for both Prereleases and Proper releases.

## 2024.1.22
### Changes:
- Corrected Various Bugs
    - Includes a bug when handling notifications from Proxmox
- Added ability for the plugin to attempt to auto-recover
- Changed the method of configuration from the use of Configurator to a custom interface.
- Added ability to create multiple "transmitters" on a single relay.
- Added ability to deactivate and activate "transmitters"
- Added ability to delete "transmitters"
- Added "Log Transmitter".
    - Currently only useful for possible debugging and as a demonstration that multiple different types of "transmitters" are possible.

## 2024.0.6
An Initial Base Functionality Use/Proof of Concept. Fully functional in the simplest sense.

* Implemented Discord Webhook
  * The username is "Gotify Repeater" or the name of the Application receiving the notification.
  * Message is Gotify Message title as a "Header" with the proper message below. (Makes use of Discord Messages' new Header Support)
* Configurator Implemented
  * ClientToken - Client that the plugin will listen to. (May belong to another user if desired.)
  * ServerURL - Defaults to `http://localhost`. If you are deploying Gotify outside of docker or have HTTPS configured this may need to be modified. Should be the URL that accesses Gotify on the local machine it is running on.
  * DiscordWebhook - The Discord Webhook that the messages are sent to.
* Displayer contains information on the Configurator values.
