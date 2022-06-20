## How Processes are modeled
In order to design models to accomplish company requirements, we decided to design models preferring the use of **message exchange**, separation of processes by its concerns and **reusable processes**. In fact, different pools have been preferred.

Firstly, models have been designed as they were described by the company, and later we provided to design some improvements by looking for automate user tasks, and enhance the whole behaviour of User Management Process.

## Forms and External Tasks definition
### Forms
Forms, either embedded or external, are defined in User Task properties: Camunda itself will provide to associate forms with the relative User Tasks.
External Forms have to be deployed in Camunda Engine in order to be displayed in the Tasklist.

### External Tasks

External Tasks also need to be defined in Service Tasks properties, with relatives External Task Type.

[Here](https://github.com/Cosmo997/ESI-2022/wiki/Application-Architecture) the full explaination of implementation of External Tasks.

## Messages Exchange between processes

Message events are events which reference a named message. A message has a name and a payload. Unlike a signal, a message event is always directed at a single recipient.

Message Exchange between processes is a fundamental part of the design of models, because in this way we can correlate messages, start processes and pass data to other processes.