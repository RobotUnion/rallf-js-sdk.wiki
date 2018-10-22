# Creating Tasks
Here is an explanation on how to create RALLF [Tasks](https://github.com/RobotUnion/rallf-sdk/wiki/Task).

There are tow ways of generating a task:
* [Manual](#manual) - you must create all files and install the sdk
* [Automatic](#automatic) - its done automatically for you

### Manual
1. Create a new folder: `mkdir test-task`
2. Change dir to created folder: `cd test-task`
3. Init npm project: `npm init`
4. Install the sdk: `npm install rallf-js-sdk --save`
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
  "name": "test-task",
  "fqtn": "com.test.task",
  "type": "web",
  "main": "src/main.js",
  "version": "1.0.0",
  "sdk_version": "1.0.0",
  "language": "nodejs",
  "skills": {
    
  }
}
```
Example of `src/main.js`:
```js
/* File: 'src/main.js' */
const rallf = require('rallf-js-sdk');

class TestTask extends rallf.Task {
  constructor() {
    super();
    this.firefox = null;
  }

  /**
   * This function will run once everything is properly loaded and set to go
   * @param {any} input
   */
  async start(input) {

    // Initialize firefox and return instance of WebDriver
    this.firefox = await this.devices.get('firefox');

    // You can log stuff via the available logger
    this.logger.debug(`Task TestTask started with robot: ${robot.kb.id}`);

    // Let's load github.com
    await this.firefox.get('https://github.com');

    // Let's get the title
    let title = await this.firefox.getTitle();

    return title;
  }
}
module.exports = TestTask ;
```
Example of `mocks/test.mock.js`:
```js
/* File: 'mocks/test.mock.js' */
module.exports = {
  robot: {
    cwd: './robots/robot-test',
    skills: {
      'com.keff.facebook': {
        methods: {
          post(data) {
            /* Here you can simulate the behaviour of the skill */
            if (!data.post_message) {
              return { error: "'post_message' parameter is required" };
            }
            return { status: 'successs', message: 'Posted: ${data.post_message}' };
          }
        }
      }
    },
    devices: [
      {
        name: 'firefox',                 // The name of the device, must match the one you request in `Devices.get(device_name)`
        driver_path: '/path/to/driver',  // Path to driver, geckodriver in this case #optional
        bin_path: '/path/to/binary',     // Path to binary, firefox in this case #optional
        headless: false                  // Only for development, if device should be headless
      }
    ]
  }
};
```

### Automatic
You can generate a project by installing rallf-js-sdk globaly `npm install rallf-js-sdk -g`,  
then you can generate a project with: `rallf-init`, wich will ask some questions.
   * You can pass `--skill` and a Skill template will be used

