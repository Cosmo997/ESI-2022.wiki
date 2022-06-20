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



### Purpose of Camunda Platform

### REST API

> The goal of the REST API is to provide access to all relevant interfaces of the engine.
