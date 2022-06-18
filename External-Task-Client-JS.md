

## About External Tasks
External Tasks are service tasks whose execution differs particularly from the execution of other service tasks (e.g. Human Tasks). The execution works in a way that units of work are polled from the engine before being completed.

**camunda-external-task-client.js** allows you to create easily such client in NodeJS.

Inside the project we used External-Task-Client-JS package to implement the behaviour of the BPMN Service Task in NodeJS and Typescript.
Grazie a questo pacchetto, é stato possibile effettuare delle sottoscrizioni a determinati TOPIC differenti per ogni Service Task, (come nei classici pattern PUB/SUB) ed intercettare il contenuto della task (variables, processKey..) che viene processata, delegando il comportamento a del codice Typescript.

## Usage

1.  Make sure to have [Camunda](https://camunda.com/download/) running.
2.  Create a simple process model with an External Service Task and define the topic as 'topicName'.
3.  Deploy the process to the Camunda Platform engine.
4.  In your NodeJS script:

```js
const { Client, logger } = require("camunda-external-task-client-js");

// configuration for the Client:
//  - 'baseUrl': url to the Process Engine
//  - 'logger': utility to automatically log important events
const config = { baseUrl: "http://localhost:8080/engine-rest", use: logger };

// create a Client instance with custom configuration
const client = new Client(config);

// susbscribe to the topic: 'creditScoreChecker'
client.subscribe("creditScoreChecker", async function({ task, taskService }) {
  // Put your business logic
  // complete the task
  await taskService.complete(task);
});
```

**Example of complete external task.**
### [Complete](https://docs.camunda.org/manual/latest/reference/rest/external-task/post-complete/)

```js
// Susbscribe to the topic: 'topicName'
client.subscribe("topicName", async function({ task, taskService }) {
  // Put your business logic
  // Complete the task
  await taskService.complete(task);
});
```

