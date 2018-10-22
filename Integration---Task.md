## Task `src/integration/task.js`
This is the class you will extend from to create your task.

## Usage
You can check better examples and explanaitions [here](https://github.com/RobotUnion/rallf-js-sdk/wiki/Creating-Tasks). e.g:
```js
class MyTask extends Task {
  constructor() {
    super();
  }

  async start(input) {
    return 'finished';
  }
}
```

## Properties
### Task.logger [`Logger`][logger]
This is a little logger available to you, this is what will be reported back to the api, when executed by an incubator.  


### Task.robot [`Robot`][robot]
Access to the robot, more info [here][robot].

### Task.devices [`Devices`][devices]
This is used to manage devices _(open, close, etc..)_.
e.g:
```js
class MyTask extends Task {
  ...
  async start(input) {
    let firefox = this.devices.get('firefox');
    this.devices.quit(firefox);
  }
  ...
}
```



## Methods
### Task.start
Signature: `async Task.start(input): any`
  * `input: any`

### Task.getName
Signature: `Task.getName(): string`

### Task.getVersion
Signature: `Task.getVersion(): string`

### Task.on
> Subscribe to internal or external events, check internal events below.

Signature: `Task.on(evt, callback): void`

### Task.off
> Removes all subscriptions for event

Signature: `Task.off(evt): void`



## Internal Events
Inside your task you can subscribe to a series of events, here is the list in order:
1. `setup`
2. `warmup`
3. `start`
4. `cooldown`
5. `finish`




<!-- ## Interface
Task Interface `src/integration/task.js`:
```ts
class Task {
  logger: Logger;
  devices: Devices;
  robot: Robot|null;
  input: any;

  /* The main of the task*/
  start() : Promise<any>|any;

  getName() : string;
  
  getVersion() : string;

  /* Subscribe to an event */
  on(event: string, fn:callback): void;

  /* Unsubscribe to an event */
  off(event: string): void;

  /* Emit event */
  emit(event: string, data: any): void;

}
```
## Properties
* logger: [Logger](https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Logger)
* robot: [Robot](https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Robot)
* devices: [Devices](https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Devices)


## Events
You can subscribe and emit your own events, or you can subscribe to any "native?" events.
List of available event:

* `setup:start`
* `setup:end`
* `start`
* `finish`

## Methods
Task gives you access to various methods to ease the process.

List of available methods:
* `start` - This is the main method of the Task, is the code that will run when everything is already setup.
* `on` - Subscribe to an event, internal or external
* `off` - Unsubscribe from an event
* `getName` - Get the nmae of your task
* `getVersion` - Get the version of your task
 -->


[logger]:https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Logger
[robot]:https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Robot
[devices]:https://github.com/RobotUnion/rallf-js-sdk/wiki/Integration---Devices