## Getting Started

### Installation
* Run `npm install rallf-js-sdk -g` to install the sdk and have access to global [commands]()

### Create simple Task
  1. Create an empty folder: `mkdir test-task && cd test-task`
  2. Init a task project with: `rallf-init`
    1. Init will ask some questions
  3. **init** will generate the following file structure (_explained below_)
```
|-- config
   `-- manifest.json
|-- mocks
   `-- test.mock.js
|-- robots
   `-- test-robot
      `-- data.json
|-- src
   `-- main.js
|-- package.json
\-- README.md
```
  * `config/manifest.json` - The [Manifest](https://github.com/RobotUnion/rallf-js-sdk/wiki/Manifest) holds information about your Task, e.g: name, version, fqtn
  * `mocks/test.mock.js` - [Mocks](https://github.com/RobotUnion/rallf-js-sdk/wiki/Mocks) are just the way of testing your tasks locally, without a [Incubator]()
  * `robots/test-robot` - [Robots]() TODO...
  * `src/main.js` - This is the main file of the task, the one that will get executed


## Running 
* `npm start`
* `rallf-runner run --task /path/to/task --mock test --input {}`  

