### Manifest - `config/manifest.json` - #outdated
This document explains what the manifest is used for an what parameters will it have.


Example manifest.json:
```json
{
  "name": "war-robot",
  "main": "src/main.js",
  "version_name": "1.0.0",
  "code_version": 0,
  "language": "nodejs",
  "type": ["web"],
  "capabilities": "<capabilities>"
}
```

### Main
Specifies wich file should be treated as the main file of the app, the file that will get executed.

### Version Name
The version of your task

### Code Version #deprecated
The version of the sdk

### Language
The language of the task can be: `nodejs` or `python`.

### Type
You can set multiple types. Defaults to standalone if not set.
* `web` - if it uses websites
* `phone` - if it uses phones
* `standalone` - is it does not use websites or phones


### Capabilities
This specifies wich device will be used, if `type = standalone` it will ignore the capabilites.
* `browserName:string` ie: firefox, chrome, etc...
* `headless:boolean` if browser should be headless or not
