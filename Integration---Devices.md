## Devices `src/integration/devices.js`
This is the class accesible at **Task.devices**

## Usage
You can make use of the devices from within your task.
e.g:
```js
class MyTask extends Task {
  ...
  async start(input) {
    let firefox = await this.devices.get('firefox'); // <<<<<
  }
  ...
}
```

## Properties
### Devices.devices `Device[]`
List of available devices.

## Methods
### Task.devices.get
> Returns instance of device, can be one of: [WebDriver](https://seleniumhq.github.io/selenium/docs/api/javascript/index.html), [WebdriverIO](http://appium.io/docs/en/commands/session/create/), ...

Signature: `async Task.Devices.get(device_name): WebDriver | WebdriverIO.Client`
  * `device_name: string`

### Task.devices.quit
> Quits a device

Signature: `async Task.Devices.quit(device): any`
  * `device: WebDriver|...`

### Task.devices.quitAll
> Quits all opened devices

Signature: `async Task.Devices.quitAll(): any`

