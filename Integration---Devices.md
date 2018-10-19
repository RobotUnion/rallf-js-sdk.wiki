## Devices `src/integration/devices.js`
This is the class accesible at **Task.devices**

## Interface
Devices Interface `src/integration/devices.js`:
```ts
class Devices {

  /**
   * This function is used to request devices, and if available it will be returned
   * @return {WebDriver}
   * @rejects if device is not found or if build fails
   */
  async get(device_name: string): Promise<WebDriver>;

  // Quit just a device
  async quit(device: WebDriver): Promise<any>;

  // Quits all opened devices
  async quitAll(): Promise<any>;

}
```



