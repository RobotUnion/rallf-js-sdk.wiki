## Logger `src/integration/logger.js`
This is the class accesible at **Task.logger**


## Interface
Logger Interface `src/integration/logger.js`:
```ts
class Logger {

  // Log a message
  log(message:string, data:any, severity:number, channel:string): void

  // Takes a screenshot of the device
  capture(device: WebDriver): Promise<any>

  // Shortcut for log with severity set to DEBUG
  debug(message:string, data:any, channel:string): void;

  // Shortcut for log with severity set to INFO
  info(message:string, data:any, channel:string): void;

  // Shortcut for log with severity set to WARN
  warning(message:string, data:any, channel:string): void;

  // Shortcut for log with severity set to ALERT
  alert(message:string, data:any, channel:string): void;

  // Shortcut for log with severity set to EMERGENCY
  emergency(message:string, data:any, channel:string): void;

  // Shortcut for log with severity set to CRITICAL
  critical(message:string, data:any, channel:string): void;

  // Shortcut for log with severity set to ERROR
  error(message:string, data:any, channel:string): void;

}
```


