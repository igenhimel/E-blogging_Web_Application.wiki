# Unit Testing Tool: [Chai](https://www.chaijs.com/) and [Mocha](https://mochajs.org/)

### Overview
Mocha is a JavaScript test framework running on Node.js and in the browser. Mocha allows asynchronous testing, test coverage reports, and use of any assertion library. Chai is a assertion library for NodeJS and the browser that can be delightfully paired with any javascript testing framework.

### Test Case & Test Suite
A test suite is a collection of tests all relating to a single functionality or behavior. A test case or a unit test is a single description about the desired behavior of the code that either passes or fails. describe and it keyword, provided by Mocha, provide structure to the tests by batching them into test suites and test cases. Test suites are batched underneath the describe keyword, and test cases are batched under the it keyword.

### Advantages of Chai and Moocha
* Very easy to learn and understand because of simple and clean syntax.
* Can run multiple tests in parallel.
* Open source and free.
* Makes asynchronous testing easy
* Has a number of installation options
* Supports any assertion library
* Integrates fairly well with NodeJS
* Is compatible with most web browsers

### Usage
* Add Chai and mocha packages to the package.json:<br/>
Run the following command-<br/>
npm i mocha chai <br/>

* Install chai-http package:<br/>
npm i chai-http <br/>

* Install supertest package:<br/>
npm i supertest <br/>

* Set up a test script in package.json:<br/>
"scripts": {<br/>
  "test": "mocha"<br/>
}<br/>

* Keep all testing files in a separate /test directory:<br/>
Run the following command-<br/>
mkdir test<br/>

* Add the testing file:<br/>
test/createPostTest.js<br/>

* Run the file to trigger the tests:<br/>
npm run test<br/>

### Testing Example
![](https://github.com/igenhimel/igenhimel_1/blob/main/ui_design/Screenshot%202021-12-29%20235113.png?raw=true)

### Result
![](https://github.com/igenhimel/igenhimel_1/blob/main/ui_design/Screenshot%202021-12-29%20143447.png?raw=true)


