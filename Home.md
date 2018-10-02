# Welcome to **Rallf SDK NodeJS Edition**!
#### A toolset for creating Tasks for [RALLF](https://alpha.rallf.com/) using [NodeJS](https://nodejs.com) and [selenium-webdriver][0].

Provides a simple and powerfull way of creating RALLF [**tasks**](https://github.com/RobotUnion/rallf-sdk/wiki/Task) and **testing**.  

#### Index
* [Getting Started](https://github.com/RobotUnion/rallf-sdk/wiki/Getting-Started)
* [Creating Tasks](https://github.com/RobotUnion/rallf-sdk/wiki/Creating-Tasks)
* [Running Tasks](https://github.com/RobotUnion/rallf-sdk/wiki/Running-Tasks)
* [Technical Docs](https://github.com/RobotUnion/rallf-sdk/wiki/Technical-Docs)



#### Simple example:
Grabs title from `https://github.com`
```js
/* File: 'src/main.js' */
const Task = require('../Execution/Task');

class MyFirstTask extends Task {
  constructor() {
    super();
  }

  run() {
    let device = this.device;
    let logger = this.logger;
    let robot = this.robot;
    let input = this.input;

    logger.debug("Task MyFirstTask started with robot: " + robot.self.alias);

    // Must return a promise
    return device.get('https://github.com/')
      .then(_ => device.getTitle())
      .then(_ => logger.debug('title: ' + _));
  }
}
module.exports = MyFirstTask;
```


[0]: https://www.npmjs.com/package/selenium-webdriver

