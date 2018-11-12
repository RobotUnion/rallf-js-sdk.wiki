There are multiple ways of running your task, [locally](#running-locally) or in the [incubator](#running-incubator).

## Running locally
`* Prefered for development *`  
Add script to package.json:  
```json
{
    "scripts": {
        "start": "rallf-runner run --input {}",
        "start:test": "rallf-runner  run -r test-robot -f mock",
    }
}
```

From the task folder run the following:
```bash
$ npm start

# Or optionally you can do:
$ node node_modules/.bin/rallf-runner run --task test_task/ --robot test-robot

# Adittionaly if you have rallf-js-sdk installed globally
$ rallf-runner run -t test_task/ -r test-robot
```
> More info on [rallf-runner](https://github.com/RobotUnion/rallf-js-sdk/wiki/CLI---runner)

## Running Incubator
You will need to install the [Incubator](https://github.com/EntropyFactory/rallf-incubator) first for this to work.
> You should test with incubator before uploading to the market, for best results.

Once you install the incubator and is running you can do:
```
$ rallf-incubator run /path/to/task --input {} -r test-robot
```