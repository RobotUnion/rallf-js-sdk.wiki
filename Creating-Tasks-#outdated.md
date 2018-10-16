# Creating Tasks - #outdated
Here is an explanation on how to create RALLF [Tasks](https://github.com/RobotUnion/rallf-sdk/wiki/Task).

There are tow ways of generating a task:
* [Manual](#manual) - you must create all files and install the sdk
* [Automatic](#automatic) - its done automatically for you **#not-supported-yet**

### Manual
1. Create a new folder
`mkdir <folder-name>`
2. Change dir to created folder:
`cd <folder-name>`
3. Init npm project
`npm init`
4. Install the sdk: 
`npm install rallf-sdk --save`
5. Now you can create the needed folder/file structure:
```
|-- config
   `-- manifest.json
|-- src
   `-- main.js
\-- package.json
```
Example of `config/manifest.json`:
```json
{
  "name": "robot-dev-example",
  "type": "web",
  "main": "src/main.js",
  "version_name": "1.0.0",
  "key": "access_key",
  "secret": "access_secret",
  "language": "nodejs|python",
  "capabilities": {
    "browserName": "firefox|chrome",
    "headless": false
  }
}
```
Example of `src/main.js`:
```js
const Task = require('../Execution/Task');

class MyFirstTask extends Task {
  constructor() {
    super();
  }

  onFinish() {
    this.logger.debug("On finish");
  }

  run() {
    let device = this.device;
    let logger = this.logger;
    let robot = this.robot;
    let input = this.input;

    logger.debug("Task Asdfsd started with robot: " + robot.self.alias);

    // Must return a promise
    return device.get('https://github.com/')
      .then(_ => device.getTitle())
      .then(_ => logger.debug('title: ' + _));
  }
}
module.exports = MyFirstTask;
```


### Automatic
Using `rallf-sdk generate`
TODO

