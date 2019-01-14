# Robot Devices

Example devices.json file:
```jsonc
{
  "firefox63": {
    "platform": "selenium",
    "kind": "driver",
    "name": "firefox",
    "bin": "firefox/firefox-bin",
    "driver": "geckodriver"
  },
  "android4.4.2": {
    "platform": "selenium",
    "kind": "remote",
    "name": "android",
    "app_package": "com.android.settings",
    "app_activity": "com.android.settings.Settings",
    "server": "http://localhost:4723"
  }
}
```