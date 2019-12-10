## Logger `src/integration/logger.js`
This is the class accessible at **Task.logger**, it is a [Loggin'JS Logger](https://github.com/loggin-js/loggin-js), check it out for more details.

## Usage:
```js
/* main.js */
class MyTask extends loggin.Task {
  warmup(){
    this.logger.debug('Debug message');
    this.logger.info('Debug message');
  }
}
```

You can change some logger options, from the manifest:
```js
/* config/manifest.json */
{
  logger: {
    level: 'INFO',
    formatter: 'detailed'
  }
}
```