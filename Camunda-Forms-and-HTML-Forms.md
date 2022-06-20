## Camunda HTML Forms

User task is performed by users in the **Tasklist Interface**, contained in _Camunda Web Applications_.

The way Tasklist works is pretty simple: during process execution, the Camunda Engine will **create tasks** based on a predefined _BPMN model_. The engine assigns those tasks to end users as defined in the model. When end users click on a task in Tasklist, they’ll see a task form that **displays information** and asks them to **enter data**. After they’ve finished working on the task form, they complete it by clicking on a button prompting the Camunda Engine to continue model execution.

There are two different types of forms that Tasklist users can implement for a user task where the form is part of the Camunda Tasklist (rather than part of an external application): **generated task forms** and **embedded task forms**.

### Generated Task Forms

Generated form metadata is edited graphically directly **inside the Modeler**, by adding form fields, set the data type, include a default value, and more.

This ease of use makes generated task forms ideal for fast **prototyping**, you can build a new form and test it in Tasklist in a matter of minutes. But there’s some core form functionality that generated task forms currently don’t support (for example, an upload of a file).

### Embedded Task Forms

Embedded task forms are **HTML** and **JavaScript** forms that are displayed directly within Tasklist. An embedded task form is simply an HTML file that you embed in your Camunda project, and it gives you much more flexibility regarding what your form looks like and the types of fields it supports.

Building an embedded task form is relatively hands-on and labor-intensive for a user, especially when compared to generated task forms.

![Screenshot 2022-06-20 at 17 43 09](https://user-images.githubusercontent.com/45004856/174637882-031de2b4-e3dd-4641-ab29-f6b8e4548368.png)

