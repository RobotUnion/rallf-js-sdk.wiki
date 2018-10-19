## Task `src/integration/robot.js`
This is the class accesible at **Task.robot**

## Interface
Robot Interface `src/integration/robot.js`:
```ts
class Robot{

  // Read a JSON file from its own root folder
  readJSON(filepath): Object;

  // Wrtiea JSON file to its own root folder
  writeJSON(filepath, object):void;

  // Check if file exists
  esists(): void;

  // Check if file exists synchronously
  esistsSync(): Boolean;

}
```



