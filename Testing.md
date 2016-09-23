## What we use?
For testing purposes we use our [Johnny](https://github.com/extremeprog-com/johnny) - powerful testing platform that makes our life much easier.

## Run tests
For running tests you need to start mongodb server on your testing machine and prepare necessary collections. If you don't have already installed mongodb please refer [Installation Guide](https://github.com/extremeprog-com/mongo-sites-api/wiki/Quick-Start-Guide) for more details.

### Start mongodb and prepare collections.
```bash
$: npm run startdb
$: prepare-site --site-name=test --free-register=true
```

### Launch tests.
You must have installed all packages from package.json file.

```bash
$: npm test
```

This command will run tests from the test folder.
Take into account that you don't need to care about starting and stopping MSA server. It is handled by test runner script.

## Write tests
```npm test``` command shows you the tests that have not been implemented yet. That means that you can try to generate and write the test by yourself. Use Johnny Generator for generating test file under the test folder.

```bash
$: johnny generate api/msa.functional.delete_user.func-test.js
```
It will prepare the file so you can start filling out cases. Once you've done you can run tests and see if it's OK or not. One of the tests purposes is to make the project as stable as possible. So if you write the test and thereby find the bug, feel free to fix it in the main code.

## Create tests
We have very precise idea about testing structure. Please refer Johnny Testing page for more details.
All the tests are written in the test_scenarios.js file. We have unit, functional and e2e tests.

