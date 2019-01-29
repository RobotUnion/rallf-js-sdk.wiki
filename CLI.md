# `rallf-js` cli
**Main cli for the rallf-js-sdk.**  
If you installed `rallf-js-sdk` **globally** you will have access to the `rallf-js` command.

> Usage: rallf-js [options] [command]

## Options:
  * `-V, --version`  Output the version number
  * `-h, --help`     Output usage information
  * `--nvc`          Don't check version

## Commands
### `run [options]`
Runs a task
#### Options:
  * `-t --task <task>`      path task, default to cwd
  * `-r --robot <robot>`    what robot to be used _(default: "nullrobot")_
  * `-i --input <input>`    tasks input
  * `-m --mocks <mocks>`    mocks folder
  * `-f --method <method>`  run method in skill _(default: "warmup")_
  * `-T --tty`              if TTY should be set
  * `-v --verbose`          shows  verbose logging
  * `-h, --help`            output usage information

### `init [options]`
Inits a rallf task project
#### Options:
  * `-h, --help`            output usage information

### `package [options]`
Packages rallf task
#### Options:
  * `-h, --help`     Output usage information
  * `-i, --input <input_path>`     The path of the task to be packaged _(default: "./")_
  * `-i, --output <output_path>`   The path output path of the packaged task _(default: "./output")_


### `publish [options]` > NOT-IMPLEMENTED-YET
Publishes rallf task to the market.

#### Options:
  * `-h, --help`     Output usage information


