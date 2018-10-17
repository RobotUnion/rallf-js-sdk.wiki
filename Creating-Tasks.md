# Creating Tasks - #outdated
Here is an explanation on how to create RALLF [Tasks](https://github.com/RobotUnion/rallf-sdk/wiki/Task).

There are tow ways of generating a task:
* [Manual](#manual) - you must create all files and install the sdk
* ~~[Automatic](#automatic) - its done automatically for you **#not-supported-yet**~~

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
|-- mocks
  `-- test.mock.js
|-- config
  `-- manifest.json
|-- src
  `-- main.js
|-- robots
  `-- test-robot
\-- package.json
```
Example of `config/manifest.json`:
```js
/* File: 'config/manifest.json' */
{
  "name": "robot-dev-example",
  "type": "web",
  "main": "src/main.js",
  "version": "1.0.0",
  "language": "nodejs",
  "skills": {
    
  }
}
```
Example of `src/main.js`:
```js
/* File: 'src/main.js' */
const rallf = require('rallf-js-sdk');

class RobotDevExample extends rallf.Task {
  constructor() {
    super();
    this.firefox = null;
  }

  /**
   * This function will run once everything is properly loaded and set to go
   */
  async run() {

    // Initialize firefox and return instance of WebDriver
    this.firefox = await this.devices.get('firefox');

    // You can log stuff via the available logger
    this.logger.debug(`Task RobotDevExample started with robot: ${robot.kb.id}`);

    // Let's load github.com
    await this.firefox.get('https://github.com');

    // Let's get the title
    let title = await this.firefox.getTitle();

    return title;
  }
}
module.exports = MyFirstTask;
```
Example of `mocks/test.mock.js`:
```js
/* File: 'mocks/test.mock.js' */
module.exports = {
  skills: {
    Facebook: {
      methods: {
        like: {
          callback: (data, task) => {
            task.emit('facebook liked', {
              data: {
                resp: 'Liked task'
              }
            });
          }
        }
      }
    }
  },
  robot: {
    cwd: './robots/robot-test'
  },
  devices: [
    {
      name: "firefox",
      path: 'C:\\Program Files (x86)\\Mozilla Firefox\\firefox.exe',
      profile: 'RobotData\\firefox-profile'
    }
  ]
};
```

### Automatic
Using `rallf-sdk generate`
TODO

