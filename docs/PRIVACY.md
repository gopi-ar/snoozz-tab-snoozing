# Privacy

#### Permissions

The extension requires the following permissions:
- **alarms** - To schedule when tabs should wake up
- **contextMenus** - To add right-click menu options for snoozing
- **idle** - To detect when your device wakes from sleep
- **notifications** - To notify you when tabs wake up
- **storage** - To save your snoozed tabs and settings
- **tabs** - To read and close tabs when snoozing

#### Data Collection
This fork does not collect or transmit click analytics or usage telemetry.

Your snoozed URLs and tab/window metadata are stored locally in your browser extension storage and are not sent to Snoozz servers.

When **Fetch Website Icons** is enabled, Snoozz requests favicons from DuckDuckGo's favicon endpoint (`icons.duckduckgo.com`) using the tab hostname to display site icons in the UI. You can disable this anytime in Settings by turning **Fetch Website Icons** to **No**.
