# Task events # DEPRECATED
Okay, so from the Task you can set a series of listeners for internal and external events, list of events [here]().

### Listening to events
The way you would setup a listener will be as follow:
```js
class MyTask extends Task {

  constructor(){
    super();

    this.on('finish', this.onFinish);          // Internal
    this.on('custom:event', this.customEvent); // Hipotetical external event
  }

  onFinish(data, event) {
    // This is an internal event, will be called when task execution ends
    // in case you need to clean or do some things
  }
  
  customEvent(data, event) {
    // This is a custom event, that the incubator will emit
  }
}
```


### Testing events _(Development)_
Okey so if you want to test the events:

`* Prefered *`  
You can use command `runner.js send-event <name> <type> <data>`
 
`* Caution *`  
Or you can write directly to the pipe located at: `.rallf/event-pipe`
  * Make sure if you do it this way, that the format is: `<name>:<type> <data>`
