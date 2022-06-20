## Camunda Platform 7

Camunda Platform 7 is a light-weight, open-source platform for Business Process Management. It is a Java-based framework supporting BPMN 2.0 for workflow and process automation, CMMN 1.1 for Case Management and DMN 1.3 for Business Decision Management.

![architecture-overview](https://user-images.githubusercontent.com/72809849/174500782-f41e5f37-6762-4442-a92a-9537aaa461da.png)

Camunda Platform is composed by **Process Engine**, **Camunda Modeler** and **Web Applications**.

### Process Engine
The process engine is a Java library responsible for executing BPMN 2.0 processes, CMMN 1.1 cases and DMN 1.3 decisions. It has a lightweight POJO core and uses a relational database for persistence. ORM mapping is provided by the MyBatis mapping framework. A process definition defines the structure of a process. A process definition _is_ the **process**. 

Camunda Platform uses [BPMN 2.0](http://camunda.org/bpmn/tutorial.html) as its primary modeling language for modeling process definitions and you can deploy processes to the process engine in BPMN 2.0 XML format. The XML files are parsed and transformed into a process definition graph structure. This graph structure is executed by the process engine.

### Camunda Modeler
Modeling tool for BPMN 2.0 and CMMN 1.1 diagrams as well as DMN 1.3 decision tables. With BPMN, you can automate your most complex business processes using an easy-to-adopt visual modeling language.

The Web and Desktop Modeler both offer the same core BPMN 2.0 Modeling experience: you can add BPMN elements from the palette on the left side of the page by dragging and dropping them onto the diagram canvas. Alternatively, you can add new elements by using the context menu that appears when you select an element in the diagram. Using the wrench icon in the context menu, you can change the type of an element in place.

### Web Applications

#### Admin
Admin is an application, accessible via http://localhost:8080/camunda/app/admin/, that allows you to configure users and groups via the engine’s [Identity Service](https://docs.camunda.org/manual/7.17/user-guide/process-engine/identity-service/) and authorizations via the engine’s [Authorization Service](https://docs.camunda.org/manual/7.17/user-guide/process-engine/authorization-service/).

#### Cockpit
Camunda Platform Cockpit is a web application for monitoring and operations. It provides access to deployed BPMN processes and DMN decisions, allows searching though running and ended instances and performing operations on these.
The Cockpit architecture is extensible allowing it to be extended through [plugins](https://docs.camunda.org/manual/7.17/webapps/cockpit/extend/plugins/).

![Camunda Cockpit](https://user-images.githubusercontent.com/72809849/174648772-5132edfa-2432-4945-9e76-7b0539fb88fb.png)

A big part of Cockpit’s functionality relies on historical data, and some of this historical data is only provided through the FULL History Level.

Therefore, to gain the full feature set of Cockpit, and not suffer any UX degradation due to unavailable data, [History Level](https://docs.camunda.org/manual/7.17/user-guide/process-engine/history/#choose-a-history-level) FULL should be set.

#### Tasklist

Tasklist is a web application that allows you to work on User Tasks. Tasklist can be accessed via http://localhost:8080/camunda/app/tasklist.
Here, users can claim user tasks and see all tasks assigned to him. Forms (either embedded or external) are displayed here, and all the users can interact with them, in order to complete them.

![Camunda Tasklist](https://user-images.githubusercontent.com/72809849/174649513-2ed5b2f0-d22b-4388-adf1-7cb488c87671.png)

### REST API

> The goal of the REST API is to provide access to all relevant interfaces of the engine.

Camunda Engine provides some REST API endpoints, where entire engine can be controlled externally.
