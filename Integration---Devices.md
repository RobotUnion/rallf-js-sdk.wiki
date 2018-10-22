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
### Task.get
> Returns instance of device, can be one of: `WebDriver, ...`

Signature: `async Task.get(device_name): any`
  * `device_name: string`

### Task.quit
> Quits a device

Signature: `async Task.quit(device): any`
  * `device: WebDriver|...`

### Task.quitAll
> Quits all opened devices

Signature: `async Task.quitAll(): any`

