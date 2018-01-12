# Welcome to **Rallf SDK NodeJS Edition**!
#### A toolset for creating Tasks for [RALLF](https://alpha.rallf.com/) using [NodeJS](https://alpha.rallf.com/)

Provides a simple and powerfull way of automating **tasks** and **testing**.  
Makes use of [wd](https://github.com/admc/wd), wich uses the json-wire-protocol to comunicate with [Selenium](http://www.seleniumhq.org/).

#### Simple example:
Grabs title from `https://github.com`
```javascript
class SimpleTask extends Task {
  constructor(){
    super()
  }
  run(){
    let device = this.device
    let logger = this.logger

    logger.debug("Started")

    device.init({ browserName: 'chrome '},
      () => {
        logger.debug("Initted");
        device.get("https://github.com", _ => {
          device.title((err, title) => {
            logger.debug(title)
            this.finish()
          })
        })
      })
  }
}
```


#### Other Languajes:
* [ ] [PHP](https://github.com/RobotUnion/rallf-php-sdk)
* [ ] Python
* [ ] C#
* [ ] Java

