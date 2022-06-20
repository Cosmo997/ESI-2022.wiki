## <ins> New Employee Purpose</ins>

**Administration Dept**

> 1. Collects all the necessary personal data from the new employee.
> 2. Generates (from a good old papermade Employee registry) the Employee ID (aka "Matricola").


**HR Dept**

> 1. Creates a new entry in the HR System.
> 2. Sends an Email to the IT department containing all the needed information.

**IT Dept**

> 1. Creates a new user in the User Management system.
> 2. Based on the initial Department the employee is assigned to, IT creates profiles in all the relevant applications.
> 3. Notifies credentials to the new employee


![Screenshot 2022-06-18 at 17 09 21](https://user-images.githubusercontent.com/50413337/174444629-d715a436-e9bb-430d-8ba5-303ae3388942.png)

### Administration Department 

In this diagram we have defined three separated pool, one for the **Administration Department**, one for the **HR Department** and the last for the **IT Department**. The first process to start is the Administration where an User Task allow to collect the relevant information of the new employee and add all on the process variables.
After that on the second User Task, thanks to the process variables binding, we can saw the previous fields filled and we just ask to insert the new Employee Id "matricola" to procede.
When the user complete this user task, a **Send Message Task** send all the information inside the process variables to the HR Dept via a Correlation Message, that is waiting for a message that told him that a new employee is created.

### HR Department

When the HR recive the message of a new employee creation, it start the UserTask that save the new employee in the HR system and notify the IT Dept to perform some actions with a Send Message Task contains all the information needed.

### IT Department

Now the IT has received the message that a new Employee is correctly generated and it need to be alse created in the User Managment System and in all the relevant application where the employee need the access to. After that the IT Notify the credential generated in the previous steps to the new employee and the process ends.

***

## <ins> Worker </ins>

![newEmployee](https://user-images.githubusercontent.com/50413337/174569820-b82af318-2dc4-4fa1-8660-6eb439dddc19.png)

## Improvements
![Screenshot 2022-06-18 at 17 06 59](https://user-images.githubusercontent.com/50413337/174444492-8b96f114-59e4-437e-984f-5dcfc5098f8e.png)

In this case the improvements exclude the HR dept and the IT dept, doing all the work with administration department and service tasks. For doing this we introduced the help desk system that can be used to comunicate with the IT dept, it will also notify the Administration dept with the outcome of the operation.
Also in this case we introduced a role inside the ticket opened to help the service task with the profile creation.  
