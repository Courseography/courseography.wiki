Table of Contents
=================

   * [Running the tests](#running-the-tests)
   * [Integration Tests](#integration-tests)
      * [Writing your first test!](#writing-your-first-test)
      * [Mocking (and why don't you cleanup?)](#mocking-and-why-dont-you-cleanup)
         * [How do I get the test data on localhost?](#how-do-i-get-the-test-data-on-localhost)
         * [Timer Mocking](#timer-mocking)
      * [Snapshot Testing](#snapshot-testing)
         * [Why we chose React-Testing-Library (RTL) over Enzyme](#why-we-chose-react-testing-library-rtl-over-enzyme)
         * [End-To-End Tests](#end-to-end-tests)

# Running the tests
`yarn test`

Under the hood, we use [Jest](https://jestjs.io/en/getting-started)

# Integration Tests

The tests use the following small graph:

![Screenshot of the fake graph for testing](https://user-images.githubusercontent.com/11246258/61259192-1cd8d600-a747-11e9-9d2b-d512b1c8748e.jpg)

We primarily use [React-Testing-Library](https://www.leighhalliday.com/introduction-react-testing-library) for writing integration tests.

## Writing your first test!
```js
import React from "react";
import Node from "../Node";
import TestGraph from "./TestGraph";

test("a Node should have the 'node' class", async () => {
  const graph = await TestGraph.build();
  const aaa100 = graph.getNodeByText("AAA100");
  expect(aaa100.classList.contains("node")).toBe(true);
});
```

1. Call the async builder which gives you a static TestGraph (a wrapper around the graph DOM element)
2. Call helper TestGraph helper functions.
	* File Location: `js/components/graph/__tests__/TestGraph.
### State Definitions
Course, Boolean and Hybrid nodes have CSS states.

Here are some images as to how they transition from each other.

#### Only Clicking
![click-fsm](https://user-images.githubusercontent.com/11246258/59152644-7813fc00-8a16-11e9-9e17-4aeb71d6ba57.jpg)

#### Only Mouse Over Event
![mouseOver-fsm](https://user-images.githubusercontent.com/11246258/59152645-79452900-8a16-11e9-86c2-3ff407d441e4.jpeg)

#### Only Mouse Out Event
![mouseOut-fsm](https://user-images.githubusercontent.com/11246258/59152646-7a765600-8a16-11e9-9427-dcfda5d4d914.jpg)



## Debugging a test with Visual Studio Code
TODO: should this be added to the repo?

Place the following code in a file called `courseography/.vscode/launch.json`
```json
{
    "configurations": [{
        "type": "node",
        "request": "launch",
        "name": "Courseography Tests",
        "program": "${workspaceRoot}/node_modules/.bin/jest",
        "args": [
            "-i"
        ],
        "disableOptimisticBPs": true,
        "skipFiles": [
            "<node_internals>/**",
            "${workspaceFolder}/node_modules/**/*.js"
        ]
    }]
}
```


## Mocking (and why don't you `cleanup`?)
Our `jest` configuration is in `package.json`. [Here are the jest config docs.](https://jestjs.io/docs/en/configuration)

`setupTests.js`

* overrides the request to the default graph (Computer Science) with the Test Graph
* the fake/test data received from the mocked fetch requests are found in `/js/components/graph/__mocks__/`

`cleanup-after-each.js`

Uses React Testing Library's cleanup and clears localStorage.

### How do I get the test data on localhost?
Add the following code to the top of `Graph.js`.

Open `localhost:8000/graph` in **incognito mode**.
```js
import fetchMock from "fetch-mock";
import testData from "./__mocks__/testData";

fetchMock.get("http://localhost:8000/get-json-data?graphName=Computer+Science",
 testData
);
```

### Timer Mocking
[Jest Timer Mocking Docs](https://jestjs.io/docs/en/timer-mocks)

Location of timers in the repo
* TimeOuts
	* Node mouseOut event
	* InfoBox mouseOut event
* Intervals
	* onButtonPress (eg: the directional and zoom/out buttons

## Snapshot Testing
[Tutorial](https://medium.com/codeclan/testing-react-with-jest-and-enzyme-20505fec4675)

We use [Enzyme](https://airbnb.io/enzyme/docs/api/) under the hood for snapshot testing.

----------

### Why we chose React-Testing-Library (RTL) over Enzyme
React Testing Library encourages [better testing practices](https://testing-library.com/docs/guiding-principles#docsNav)
> The more your tests resemble the way your software is used, the more confidence they can give you.

We decided on React Testing Library for the bulk of the work but decided to keep Enzyme as well for Snapshot testing. Snapshot testing is great for preventing accidental changes to DOM elements.

### End-To-End Tests
[Cypress.io]()
Start Cypress with
```bash
yarn run cypress open
```

**Why Cypress over Selenium?**
https://www.cypress.io/how-it-works/