# rallf-js-sdk `rallf-runner` 

> Usage: rallf-runner [options] [command]

## Options:
  * `-V, --version`  Output the version number
  * `-h, --help`     Output usage information
  * `--nvc`          Don't check version

## Commands
### run [options]
Runs a task
#### Options:
  * `-t --task <task>`      path task, default to cwd
  * `-r --robot <robot>`    what robot to be used (default: "nullrobot")
  * `-i --input <input>`    tasks input
  * `-m --mocks <mocks>`    mocks folder
  * `-f --method <method>`  run method in skill (default: "warmup")
  * `-s --subroutines`      shows all subroutines it has executed, list of fns
  * `-T --tty`              if TTY should be set
  * `-v --verbose`          shows  verbose logging
  * `-h, --help`            output usage information