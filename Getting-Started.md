## Dependencies
You will need to have [NodeJS](https://nodejs.org/es/) and [npm](https://www.npmjs.com/get-npm) installed.
> Recomended to have Firefox installed as well as [geckodriver](https://github.com/mozilla/geckodriver/releases)

## Installation
* Run `npm install rallf-js-sdk -g` to install the sdk and have access to global [commands](https://github.com/RobotUnion/rallf-js-sdk/wiki/CLI)

## Create simple Task
  1. Create an empty folder: `mkdir test-task && cd test-task`
  2. Init a task project with: `rallf-js init`  
     2.1. Init will ask some questions
  3. **init** will generate the following files:
  * `config/manifest.json` - The [Manifest](https://github.com/RobotUnion/rallf-js-sdk/wiki/Manifest) holds information about your Task, e.g: name, version, fqtn
  * `mocks/test.task.com/index.js` - [Mocks](https://github.com/RobotUnion/rallf-js-sdk/wiki/Testing:-Mocks) are just the way of testing your tasks locally, without a [Incubator]()
  * `robots/test-robot/` - [Robots]() TODO...
  * `src/main.js` - This is the main file of the task, the one that will get executed


## Create simple Skill
1. Follow the steps above until 2.
2. In step 2 pass `--skill` option, this will generate a skill template for you
3. It will create the same structure as above.

## Running 
### Running a task
  * `npm start`
  * `rallf-js run --robot test-robot --input {}`    
    
### Running a Skill
  * `npm run run:getTitle`
  * `rallf-js run -r test-robot --method getTitle`    
      * If method is passed it will asume it is a skill and will run that method


You will now if everything went OK  
Now you can have fun! 🤖
