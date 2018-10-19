## Task `src/integration/robot.js`
This is the class accesible at **Task.robot**

## Interface
Robot Interface `src/integration/robot.js`:
```ts
class Robot{

  // Read a JSON file from its own root folder
  readJSON(filepath: string): Object;

  // Wrtiea JSON file to its own root folder
  writeJSON(filepath: string, object: Object): void;

  // Check if file exists
  exists(filepath: string, callback: function): void;

  // Check if file exists synchronously
  existsSync(filepath: string): Boolean;

}
```



