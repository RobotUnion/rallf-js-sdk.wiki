### Manifest - `config/manifest.json`
This document explains what the manifest is used for an what parameters will it have.


Example manifest.json:
```jsonc
{
  "name": "war-robot",
  "main": "src/main.js",
  "version": "1.0.0",
  "sdk_version": "0.0.9",
  "fqtn": "com.example.task", // Must be a valid FQDN, FQTN (Fully Qualified Task Name)
  "language": "nodejs",
  "type": "task",
  "skills": {
    // A series of skills and methods that the task will use
    "Facebook": [
      "like"
    ]
  }
}
```

### Main
Specifies wich file should be treated as the main file of the app, the file that will get executed.

### Version Name
The version of your task

### Sdk Version
The version of the sdk used

## FQTN
This is a unique identifier for your task, must be a valid [FQDN](https://es.wikipedia.org/wiki/FQDN)

### Language
The language of the task can be one of:
* [NodeJS](https://github.com/RobotUnion/rallf-js-sdk)
* [Python](https://github.com/RobotUnion/rallf-python-sdk)

### Type
If your task is a task or a [skill](https://github.com/RobotUnion/rallf-js-sdk/wiki/Skill):
* `task` - Main type
* `skill` - Does very specific things, may manage credentials

