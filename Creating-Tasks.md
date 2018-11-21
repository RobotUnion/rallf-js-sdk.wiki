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
|-- config
  `-- manifest.json
|-- src
  `-- main.js
|-- mocks
  `-- test.mock.js
|-- robots
  `-- nullrobot
\-- package.json
```
  * `config/manifest.json` - The [Manifest](https://github.com/RobotUnion/rallf-js-sdk/wiki/Manifest) holds information about your Task, e.g: name, version, fqtn
  * `src/main.js` - This is the main file of the task, the one that will get executed
  * `mocks/test.task.com/index.js` - [Mocks](https://github.com/RobotUnion/rallf-js-sdk/wiki/Testing:-Mocks) are just the way of testing your tasks locally, without a [Incubator]()
  * `robots/nullrobot/` - [Robots](https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Robot) TODO...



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
const { Task } = require('rallf-js-sdk');


/**
 * TestTask task opens github and returns the title of the page upon it is loaded.
 * To learn more about javascript selenium api, see https://seleniumhq.github.io/selenium/docs/api/javascript/index.html
 */
class TestTask extends Task {
  constructor() {
    super();
    this.firefox = null;
  }

  /**
   * Warmup function, used to load browsers ahead of time, before start method is called
   */
  async warmup() {
    this.logger.debug('warmup');

    // Initialize firefox and get instance of WebDriver
    this.firefox = await this.devices.get('firefox');  
  }

  /**
   * This function will run once everything is properly loaded and set to go
   * @param {any} input - this is the input of your task, provided by the consumer
   */
  async start(input) {
    // You can log stuff via the available logger
    this.logger.debug(`${this.name} started`);

    // Let's load github.com
    await this.firefox.get('https://github.com');

    // Let's get the title
    let title = await this.firefox.getTitle();

    return title;
  }

 
  /**
   * This function will happen once start finishes, and before killing execution
   * You can get rid of devices by yourself here, or they will be closed after
   */
  async cooldown() {
    this.logger.debug('cooldown');
    await this.devices.quit(this.firefox);
  }
}
module.exports = TestTask;
```

Example of `robots/nullrobot/devices.json`:
```js
/* File: 'robots/nullrobot/devices.json' */
{
  "firefox": {
    "platform": "selenium",
    "kind": "driver",
    "device": "firefox"
  }
}
```

### Automatic 
You can generate a project by installing rallf-js-sdk globaly `npm install rallf-js-sdk -g`,  
then you can generate a project with: `rallf-init`, wich will ask some questions.
   * You can pass `--skill` and a Skill template will be used
> Check [`rallf-init`](https://github.com/RobotUnion/rallf-js-sdk/wiki/CLI---init) for more info
