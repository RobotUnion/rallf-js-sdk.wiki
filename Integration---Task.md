## Task `src/integration/task.js`
This is the class you will extend from to create your task.

## Interface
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

  /* Delegate to local skill */
  delegateLocal(skill_id: string, skill_method: string, skill_data: string, options: any ): Promise<any>;

  /* Delegate to remote skill */
  delegateRemote(skill_id: string, skill_method: string, skill_data: string, options: any ): Promise<any>;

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
* `on` - 
* `off` - 
* `getName` - 
* `getVersion` - 
* `delegateLocal` - 
* `delegateRemote` - 

