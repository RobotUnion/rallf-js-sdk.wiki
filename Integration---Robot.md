## Robot`src/integration/robot.js`
This is the class accesible at **Task.robot**

## Interface
Robot Interface `src/integration/robot.js`:
```ts
class Robot{

  // Read a JSON file from its root folder
  readJSON(filepath: string): Object;

  // Write JSON file to its root folder
  saveJSON(filepath: string, object: Object): void;

  // Read a JSON file from its root folder
  readFile(filepath: string): Buffer;

  // Save a file to its root folder
  saveFile(filepath: string, data: any): void;

  // Check if file exists
  exists(filepath: string, callback: function): void;

  // Check if file exists synchronously
  existsSync(filepath: string): Boolean;

  // Delegate to local skill
  delegateLocal(skill_id: string, skill_method: string, skill_data: string, options: any ): Promise<any>;

  // Delegate to remote skill
  delegateRemote(skill_id: string, skill_method: string, skill_data: string, options: any ): Promise<any>;

}
```
* []
* `delegateLocal` - This delegates an action or function to a [Skill](https://github.com/RobotUnion/rallf-js-sdk/wiki/Type:-Skill)
* ~~`delegateRemote` - #not-implemented~~


