## Task
This is the main type of Task, the ones that will be consumed by the end-user. And will be used from [market.rallf.com]().

## Creating Tasks
You can create tasks [manually][manually] or using [rallf-init][automatic]


## Testing Tasks
### Skills 
When you are developing tasks you can test skills using [Mocks](), wich are the way of testing skills when you don't have an [Incubator]() installed.  

Let's say your task will use the skill **com.keff.fac3ebook**:
```ts
class Test extends rallf.Task {
  ...
  async postToFacebook(msg) {
    await this.robot.delegateLocal('com.keff.fac3ebook', 'post', { post_message: msg });
  }
  ...
}
``` 
Then for testing purposes you should create this mock:
```js
/* file: mocks/com.keff.fac3ebook/index.js */
module.exports = {
  methods: {
    post(data) {
      /* Here you can simulate the behaviour of the skill */
      if (!data.post_message) {
        return { error: "'post_message' parameter is required"};
      }
      return { status: 'successs', message: 'Posted: ${data.post_message}'};
    }
  }
}
```
And when you run your task you could pass `--mock_path mocks`, and that mock path will be used.


### Devices
If you want to test with devices, you must add them to your robot.

Adding a device by hand, you should add the following to your robot:
```js
/* file: robots/test-robot/devices.json */
{
  "firefox": {
    "platform": "selenium",
    "kind": "driver",
    "device": "firefox"
  }
}
```
Then when running you can pass the robot passing `--robot test-robot` to [rallf-runner](https://github.com/RobotUnion/rallf-js-sdk/wiki/CLI---runner) 

### Events # Unstable - DONT USE
You can also test external events making use of [rallf-runner send-event](), wich allows you to send events to your task.

Let's say you have this task:
```ts
class Test extends rallf.Task {
  ...
  async start(msg) {
    this.on('event:custom', this.customEvent);
    this.waitFor('event:finish'); // Waits for event 'event:finish' before finishing #not-implemented
    return new Promise();
  }

  customEvent(data, event) { ... }
  ...
}

```

Then to test it you can do from another terminal window:   
`rallf-runner send-event event custom {}`


[manually]:https://github.com/RobotUnion/rallf-js-sdk/wiki/Creating-Tasks#manual
[automatic]:https://github.com/RobotUnion/rallf-js-sdk/wiki/Creating-Tasks#automatic
