## Task `src/integration/Task.js`
This is the class you will extend from to create your task.




Task Interface `src/integration/Task.js`:
```ts
class Task {
   logger: RallfLogger;
   device: WebDriver;
   robot: any;
   input: any;

  run();

  mock();

  /* lifecycle hooks */
  /* Executed once the task has finished */
  onFinish(x);

  /* Runs before running the task */
  onBeforeStart(x);


  /**
   * @method setDevice
   * @param { JSON } device 
   */
  setDevice(device);

  /**
   * @method setRobot
   * @param { JSON } robot 
   */
  setRobot(robot);

  /**
   * @method setInput
   * @param { JSON } input 
   */
  setInput(input);

  /**
   * @method setLogger
   * @param { RallfLogger | ConsoleLogger } logger 
   */
  setLogger(logger);
}
```
