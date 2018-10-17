### Manifest - `config/manifest.json`
This document explains what the manifest is used for an what parameters will it have.


Example manifest.json:
```jsonc
{
  "name": "war-robot",
  "main": "src/main.js",
  "version": "1.0.0",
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

### Language
The language of the task can be: `nodejs` or `python`.

### Type
If your task is a task or a [skill](https://github.com/RobotUnion/rallf-js-sdk/wiki/Skill):
* `task` - Main type
* `skill` - Does very specific things, may manage credentials

