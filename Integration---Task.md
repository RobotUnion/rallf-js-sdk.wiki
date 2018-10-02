## Task `src/integration/Task.js`
This is the class you will extend from to create your task.

## Interface
Task Interface `src/integration/Task.js`:
```ts
class Task {
   logger: RallfLogger;
   device: WebDriver;
   robot: any;
   input: any;

  /* Executed if env is REAL*/
  run();

  /* Executed if env is TEST */
  mock();

  /* lifecycle hooks */
  /* Executed once the task has finished */
  onFinish(x);

  /* Runs before running the task */
  onBeforeStart(x);
}
```


## Hooks
Hooks are methods that if implemented will be executed during the execution lifecycle.  
If you implement, for example, the `onBeforeStart` hook, it will be executed just before launching the execution.

Available hooks:
* `onBeforeStart` - will be executed just before launching the execution
* `onFinish` - will be executed after the execution ends
* `will be adding more in the future`


## Methods
Task gives you access to various methods to ease the process.

List of available methods:
* `run` - This is the main method of the Task, is the code that will run when everything is already setup.
* `mock` - This will be executed if environment is TEST

