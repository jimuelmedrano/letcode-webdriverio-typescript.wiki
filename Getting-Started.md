# Setting up work environment
After installing the tools and running a successful sample run, you can set up the work environment in order to have an organized code base.

## Naming convention
Naming folders and files in a similar pattern will help the development become much easier to understand. here are the suggested naming conventions for wdio:
* Folder names: sample-folder-name
* Feature files: sample-test.feature
* Page objects: sample-test.page.ts
* Step definitions: sample-test.ts

Notice how the name (sample-test) is similar in all files and the only difference are their file extension, this will help us to track what files are connected to each other.

## Organizing folder structure
First is to organize the folders. the default folder structure is like this:

![image](https://user-images.githubusercontent.com/42688255/218468404-738e43cf-b0a3-4241-a7aa-67068120e5f0.png)

This folder structure will be harder to organize once the project becomes bigger. In order to create an environment that is easier to handle, separate the feature folder, page-objects folder, and step-definitions folder. here is an example:

![image](https://user-images.githubusercontent.com/42688255/218470790-dd53fcb9-cffa-4895-9289-485710e74dd1.png)

In the photo above, the folders are separated but are still inside a new folder called wdio-test, this folder will be the main access to our codes. When the project becomes bigger and we have to create other folders that are not directly part of code like config files, we can then create new folders outside wdio-test. 

After organizing the folders, **Don't forget to edit the folder paths in wdio.config.ts**. if you forget to change that, your code will not run.
First is to edit the spec for feature files: 

![image](https://user-images.githubusercontent.com/42688255/218472443-c763c3ab-ecb5-4861-ad0b-fa173fa1a8dd.png)

Second is to edit the cucumberOpts for step definition path: 
![image](https://user-images.githubusercontent.com/42688255/218472705-dc8b6d80-c9bc-4603-a106-e7ab0fad3e52.png)


After setting up all of these, try to run the sample test again to test if the new setup works.

## Environment Variables
Using environment variables will make the code much easier to configure.

First step is to install the env-cmd package `npm install env-cmd --save-dev`
for more information you can check: https://www.npmjs.com/package/env-cmd
![image](https://user-images.githubusercontent.com/42688255/218474287-c42fa240-8343-42d5-a1cf-8b42ffabf55b.png)

Notice how the env-cmd is added in the package.json. this is because of the --save-dev flag. whenever you install a new package, make sure to add `--save-dev` flag in order to save it in the package.json

Second step is to create a new file called _.env_ and input the variables you want to set. sample here are the variables from sample test feature file:
![image](https://user-images.githubusercontent.com/42688255/218476392-a7ae3ff9-8377-4d48-bd6a-5038cec7b116.png)

The feature step is also modified to remove the variable from the feature since we will access the one in the .env

Third step is to change the step-definition to match the new feature file:
![image](https://user-images.githubusercontent.com/42688255/218478880-3f5e6a22-0883-4e20-922a-d61b061f1da5.png)

Fourth step is to change the function in the page-object to use the environment variable. you can call the environment variable using `process.env.VARIABLE_NAME`
![image](https://user-images.githubusercontent.com/42688255/218479539-430e0b25-8b3d-45dd-b831-1c068b99c59c.png)

Last step is to create a command in the package.json and use env-cmd:
![image](https://user-images.githubusercontent.com/42688255/218479851-e72d99fe-2580-40bd-9b0b-ca67a62c42ab.png)

in the photo above, you will notice that the first command in the script is the default command and the second one uses the env-cmd

now you can run the new test by running `npm run envtest`

## Create test typescript file
Creating test typescript file will help you experiment with typescript codes. this file will be ignored in the github releases so you should input the file in the .gitignore

First step is to just create a new typescript file with name _typescript-test.ts_
inside the file input a sample code `console.log('this is typescript sample file')`
also add a new script in the package.json `"test-typescript": "env-cmd npx ts-node typescript-test.ts"`
![image](https://user-images.githubusercontent.com/42688255/218482037-d687f27d-ce50-44dc-bbba-53cb0eff3571.png)

In order to run the command, remove the line of code in the package.json as indicated in the photo above. `Note that this is temporary only. put back the code in order to run the other tests`

## Using Tags
To select which tests will be included in the run, you can use tags. in the feature file just put @tagname with tagname replaced by any tags you want
![image](https://user-images.githubusercontent.com/42688255/218485015-54ed92e5-d6c0-4330-a0c8-fcec919aa9da.png)

After putting the tag in the feature file, create a new command to run the tagged feature, here is a sample script:
`"sampletag": "env-cmd wdio run ./wdio.conf.ts --cucumberOpts.tagExpression='@sampletag'"`

now try running the tagged feature by running `npm run sampletag`

# Development Flow
Development flow for webdriverio typescript will be the following order:
1. Prepare test case (Jira test ticket or similar)
2. Create new github branch
3. Create feature file
4. Use cuke extension to generate and copy test step
5. Create step-definition file
6. Paste the generated test step and clean the code (add async, add variables if needed)
7. Create page object
8. Get element xpaths needed
9. Create functions in the page object to execute command
10. Call the functions in the step-definition file
11. Run the code 

# Setting Up Headless Option
Headless setup is needed to test the script without opening a browser. This will be useful for large scale tests like regression.

To setup the headless option, first we need to add the headless variable in the environment file. Its default value will be **N** which means the test will open a browser every run.
![image](https://user-images.githubusercontent.com/42688255/225624067-e1ebe5bc-3941-40e6-bb43-ee54328200b7.png)

Next is to add the constant variable in the _wdio.conf.ts_ file to instantiate the variable every run.
![image](https://user-images.githubusercontent.com/42688255/225629735-bb83666a-f237-4b37-9f65-66f62d3a000b.png)

Then add the following code in the capabilities:

        browserName: 'chrome',
        "goog:chromeOptions": {
            args: HEADLESS === 'Y' ? [
                "--disabled-web-security", 
                "--headless", 
                "--disable-dev-shm-usage",
                "--no-sandbox",
                "--window-size=1920,1080"
            ] : []
        },
        acceptInsecureCerts: true,
        timeouts: {
            implicit: 10000,
            pageLoad: 20000,
            script: 30000
        }

# Setting Up Log Level
Log level is also needed to be added in the environment variables as we might need different log levels depending on test runs (local or CI).

To setup the log level, add the DEBUG variable in the .env file. the default value will be **Y** which means that the log level will be DEBUG
if we set the value to **N** then the log level should be ERROR to minimize the logs to just errors and spec result.
![image](https://user-images.githubusercontent.com/42688255/225626830-eec206fa-f030-41dc-90d8-091a51234326.png)

Then add the constant to the wdio.conf.ts
![image](https://user-images.githubusercontent.com/42688255/225626999-47ddb1ce-e897-4036-8e37-0d429a233c8b.png)

And just change the log level to the variable
![image](https://user-images.githubusercontent.com/42688255/225630017-31dd524d-5933-4a18-8759-8af8dfb0dcd8.png)


