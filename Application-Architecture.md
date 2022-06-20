Application Architecture

1. Workers
  1.1 Main
  1.2 External Tasks Implementation

![Project Architecture](https://user-images.githubusercontent.com/50413337/174571388-9eda411e-a4c3-483b-ab42-212c6df38793.jpg)


## Integration of External Task Client Library

As seen in [External Task Client JS](LINK) section, the said library allows us, through API subscriptions, to implement some external tasks of the defined models in Camunda Platform.

**Integration** of this library in the project consists to **design** the application **architecture** in order to define **executable external task** and **manage subscriptions** of tasks in the model, so that defined functions would have been triggered when a task is activated.

Design application architecture means also following principles of **maintenability**, **reusability** and **organization** of the project.

---


### Subscription Manager

Management of Client Subscriptions is delegated to a specific class who is responsible to configure, start and stop subscriptions to topics of the model.
Each Client of [External Task Client JS](LINK) refers to _one and only one_ topic of the model, so that management of external implementation of tasks is **individually** and each topic is associated with one **Client Object**
![SubManager](https://user-images.githubusercontent.com/72809849/174499314-f1887742-4572-4ec8-aab5-9336f37ea808.png)

##### Main idea of SubManager:

Main idea of SubManager is having a class responsible of subscription and execution of a outwardly defined task.
SubManager Class does not care about which topic is subscribed and which operations are performed when the topic is reached, in this way we can keep the class clean, generic, reusable and agnostic of implementation of external tasks.

_SubManager Class_ has a simple implementation:

- **Generate** a new client for each subscription, and to accomplish this purpose, the class require a **ClientBuilder object** in its constructor.
- **Subscribe** to a specific topic provided by parameter.
- **Execution** of a method when the token reaches the said topic in Camunda Platform.

In order to execute a function that contains implementation of a External Task, and to operate in _task_ and _taskService_ objects, a interface called **IExternalTask** is defined.

---

### External Task Interface
![IExternalTask](https://user-images.githubusercontent.com/72809849/174499297-0aa3b2c8-2e13-408a-a782-56f05f013ef8.png)
IExternalTask Interface define a **contract** to be respected by classes who want to define an implementation of an external task.

The Interface provides a definition of only one method, which takes two parameters of respectively types '_Task_' and '_TaskService_', used to **operate** and **communicate** with _Camunda Platform_. Return type is a Promise because the method is designed to be **executed asynchronously**.

Example of **Implementation**:
![DeactiveAccountExternalTask](https://user-images.githubusercontent.com/72809849/174499360-3ac2369f-f202-4c62-9819-4873947203e6.png)


### Variables Exchange between application and Camunda Platform

Exchange of variables in the application is made by the use of an object of type '_Task_', defined in [External Task Client JS](LINK) library, which through API _obtains_, _set_ and _create_ **execution variables** in the process.

Example of **Variable Get**:
![Variables Exchange: GET](https://user-images.githubusercontent.com/72809849/174499333-f6b24c80-3527-4fbc-90af-cfaf876f0c4d.png)

New variables to be added in the process needs to be passed once a task is **completed**.

Variables in Camunda Platform can be of **various type** (by Java Types), or also serialized as JSON, which make simpler the management of data between processes and external tasks.
