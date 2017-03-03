**Step-by-Step Tutorial install nightwatch**

Step1: Download Nodejs from https://nodejs.org/en/  

Step2: Create a folder and name it as per your project

Step3: cd into your project

Step4:  Install nightwatch
npm install nightwatch --save-dev
or
npm install -g nightwatch
Note: while the Nightwatch docs instruct to install globally (-g), we prefer to always install devDependencies locally to the project and list them explicitly in package.json so it's clear to everyone viewing/using the project exactly which version is required to run the tests.

Step5:  Install selenium-download

In order to run Browser tests Nightwatch uses Selenium. Create a folder named selenium in your project. 
Visit: http://www.seleniumhq.org/download/ and download the latest version and place it inside the selenium folder

Step6:  Configuration

Once you've installed nightwatch, you will need to create a configuration file.
Some Nightwatch tutorials use a nightwatch.json file; this is good for the most basic cases but if you want to use variables in your configuration we recommend using a .js file; specifically called nightwatch.conf.js. Save this file to your project directory.

**Procedure to Install Cucumber.js**
Step1: 
$ npm install --save-dev cucumber

**Global installation**
you can also install cucumber globally
$ npm install -g cucumber

Step2:
Install nightwatch-cucumber

$ npm install --save-dev nightwatch-cucumber

Step3: To run your tests in Phantom
npm install phantom.js-prebuilt

**Different ways to execute the test**

To execute all tests under tests folder, cd  to project directory, 
To run all tests(nightwatch installed globally): 

$node nightwatch  

To execute all tests under tests folder, cd  to project directory,
To run all tests(nightwatch installed locally): 

$node_modules.bin\nightwatch  

To run tests with tag named tagname

$node nightwatch  --tag tagname 

To run test in chrome environment. Replace chrome with other browser name based on the need. Remember to download the driver for browser and place it inside the bin folder and define the driver path in the config file

$node nightwatch  --env chrome

**Procedure to get Cucumber-HTML-Report**

Step1: cd to your project
Step2: npm install -g cucumber-html-report
Step3: Add new .js file in \tests folder and paste the below content and update the path accordingly

const report = require('cucumber-html-report');

report.create({

source:       './cucumber.json',      // source json 

dest:         './reports',                   // target directory (will create if not exists) 

name:         'report.html',                 // report file name (will be index.html if not exists) 

screenshots:  './screenshots',               // Path to the directory of screenshots. Optional. 

})

.then(console.log)

.catch(console.error);

Step4: Once test executed, a report.html file created in report folder and on double clicking the same, opens a report in html 

**Procedure to get Nightwatch html report**

When you run your scripts via nightwatch, it generate reports ending with .xml files kept under reports folder .  after this step,
run command as 

nightwatch-html-reporter -d  

nightwatch-html-reporter works directly only if you have had installed the package globally.

**Some of common commands methods for performing various operations on the page **

*setValue() *- Can be used to set the value of a form element or to send a sequence of key strokes to an element

*getValue() *- Returns a form element current value

*clearValue() *- Clear a textarea or a text input element's value

click() - Simulates a click event on the given DOM element

*perform() *- Can be useful if you want to read variables set by other commands.

windowMaximize() - Maximizes the current window

url()

*switchWindow() *-Change focus to another window. The window to change focus to may be specified by its server assigned window handle

Eg for switchWindow()
this.windowHandle= function() {
    browser
    .window_handles(function(result) {
      var temp = result.value.length;
      console.log("Number of window handles is now " + temp);         // Since two windows are open we need to get the window ids
      this.switchWindow(result.value[temp - 1]);               // and switch focus to the new window so that the next command is run against it
    });
    return browser;
  };

waitForElementVisible() -Waits a given time in milliseconds for an element to be visible in the page before performing any other commands or assertions

frame() - Switch to the frame name passed

closeWindow() - Close the current window

getText()  - Returns the visible text for the element

*getAtrribute() *- Retrieve the value of an attribute for a given DOM element

acceptAlert()

*end() *- Ends the session

.assert - when an assertion fails, the test ends, skipping all other assertions.

.verify - when an assertion fails, the test logs the failure and continues with other assertions.

pause - Suspends the test for the given time in milliseconds

useXpath() - Sets the locate strategy for selectors to xpath

useCss() - Sets the locate strategy for selectors to css selector

*elementIdText() * - Returns the visible text for the element.