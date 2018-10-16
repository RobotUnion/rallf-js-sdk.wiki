# Running Tasks

There are multiple ways of running your task, [locally](#running-locally) or in the [incubator](#running-incubator).


## Running locally
`* Prefered for development *`  
Add script to package.json:  
```json
{
    "scripts": {
        "run": "rallf-js-sdk run --input {}",
        "run:test": "rallf-js-sdk run --mock test --input {}",
    }
}
```

From the task folder run the following:
```bash
$ npm run run
# Or optionally you can do:
$ node node_modules/rallf-sdk/bin/rallf-js-runner.js .
```

## Running Incubator
You will need to install the [Incubator](https://github.com/EntropyFactory/rallf-incubator) first for this to work.
> You should test with incubator before uploading to the market, for best results.

Once you install the incubator and is running you can do:
```
$ robot-executor execute /path/to/task
```