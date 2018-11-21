## Robot`src/integration/robot.js`
This is the class accesible at **Task.robot**

## Usage
You can make use of the robot from within your task.
e.g:
```js
class MyTask extends Task {
  ...
  async start(input) {
    this.robot.delegateLocal('skill.example.com', 'testMethod', {}).then();
  }
  ...
}
```

### Methods

### Robot.delegateLocal
Signature: `Robot.delegateLocal(skill_id, skill_method, skill_data, options): Promise<any>`
  * `skill_id: String`
  * `skill_method: String`
  * `skill_data: any`
  * `options: any`

### Robot.delegateRemote
Signature: `Robot.delegateRemote(skill_id, skill_method, skill_data, options): Promise<any>`
  * `skill_id: String`
  * `skill_method: String`
  * `skill_data: any`
  * `options: any`
<!--
### Robot.saveJSON
Signature: `Robot.saveJSON(filepath, json, options): void`
  * `filepath: String`
  * `json: Object`
  * `options: any`

### Robot.readJSON
Signature: `Robot.readJSON(filepath, options): Object`
  * `filepath: String`
  * `options: any`

### Robot.saveFile
Signature: `Robot.saveFile(filepath, data, options): void`
  * `filepath: String`
  * `data: any`
  * `options: any`

### Robot.readFile
Signature: `Robot.readFile(filepath, options): Buffer`
  * `filepath: String`
  * `options: any`

### Robot.createFile
> Create a file even if sub-directories do not exist

Signature: `Robot.createFile(filepath, data, options): void`
  * `filepath: String`
  * `data: any`
  * `options: any`

### Robot.exists
Signature: `Robot.existsSync(filepath, callback): Boolean`
  * `filepath: String`
  * `callback(exists: Boolean): Function`

### Robot.existsSync
Signature: `Robot.existsSync(filepath): Boolean`
  * `filepath: String`

### Robot.ensureFile
> Ensures a file exists, if not it will create the file and necesary directories
 
Signature: `Robot.ensureFile(filepath): void`
  * `filepath: String`

### Robot.ensureDir
> Ensures a directory exists, if not it will create the directory and necesary sub-directories

Signature: `Robot.ensureDir(dirpath): void`
  * `dirpath: String`-->