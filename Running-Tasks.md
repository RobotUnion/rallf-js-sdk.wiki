# Running Tasks

There are multiple ways of running your task, [locally](#running-locally) or in the [incubator](#running-incubator).


## Running locally
`* Prefered for development *`

From the task folder run the following:
```
$ npm run launch
$ node node_modules/rallf-sdk/bin/rallf-js-runner.js .
```

## Running Incubator
You will need to install the [Incubator](https://github.com/EntropyFactory/rallf-incubator) first for this to work.

Once you install the incubator and is running you can do:
```
$ robot-executor execute /path/to/task
```