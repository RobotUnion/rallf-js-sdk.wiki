There are multiple ways of running your task, [locally](#running-locally) or in the [incubator](#running-incubator).

## Running locally
`* Prefered for development *`  
Add script to package.json:  
```json
{
    "scripts": {
        "start": "rallf-runner run --input {}",
        "start:test": "rallf-runner  run --mock test --input {}",
    }
}
```

From the task folder run the following:
```bash
$ npm start
# Or optionally you can do:
$ node node_modules/.bin/rallf-runner run --task test_task/ --mock test
```

## Running Incubator
You will need to install the [Incubator](https://github.com/EntropyFactory/rallf-incubator) first for this to work.
> You should test with incubator before uploading to the market, for best results.

Once you install the incubator and is running you can do:
```
$ robot-executor execute /path/to/task
```