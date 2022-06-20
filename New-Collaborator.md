
## <ins> New External Collaborators Purpose</ins>

**Dept Mgrs.**

> 1. Opens a ticket on the IT's Help Desk system asking for the creation of the new Collaborator, providing minimal information about the new entry.

**IT Dept.**

> 1. Creates a new user in the User Management system, giving an "Account end" date, based on the estimated completion date given by the Dept Mgrs.
> 2. Based on the collaborator role (as communicated by the Dept Mgrs), IT creates profiles in all the relevant applications.
> 3.Notifies credentials to the new collaborator - Closes the Help Desk ticket

<img width="1069" alt="Screenshot 2022-06-18 at 11 24 17" src="https://user-images.githubusercontent.com/45004856/174431506-abbe744b-103a-416b-ba48-5f0ae6ee594a.png">



In this diagram we used two black boxes to represent the help desk system and the new collaborator while we have represented the IT dept and the Mgrs dept across two pools.\
The first process to start is the Mgrs dept one, where the information of the new collaborator is saved in a papermade register and then a ticket is opened within the help desk system.\
The help desk system notifies the IT dept about the ticket creation and make the process start, where a sub-process and a call activity are executed within it.\
Finally the profiles in all relevant application are created and the user and the Dept Mgrs are notified through the help desk.

## <ins> User Creation Process</ins>

The Creation of Users is provided by the **IT Department** in Loccioni.
Once data comes from the Help Desk System to IT Department, User Data is **processed** in order to accomplish these features:

- Create an user and save it in a User Management System (Database).
- Create user profiles in all relevant applications.
- Notify credentials to the user.
- Provide to calculate a deadline (end date) for the user.
- Provide to deactive user once the deadline is reached.

The user creation in the database is made by a **subprocess** in the model who contains either a **User Task** and a **Service Task**.

The first task is completed by a User in IT Department who supplies Username and Password for the External Collaborator.

The second task is implemented as External Task and is responsible to calculate the End Date of the Collaboration based on Creation Date.

A _parallel gateway_ is placed right next the subprocess, and the following task is executed in parallel:

- Creation of the collaborator profiles in all relevant applications, made by the User in IT Department. Then Credentials for the applications are notified to the Collaborator and finally is requested the closing of the Ticket in Help Desk.
- Start the process responsible to [Deactivate Account](LINK) when deadline is reached.

The exchange of data between participants and processes is implemented in Camunda via [Message Correlation](LINK).

## <ins> Structures</ins>

Different structures are used in this model to accomplish the purpose of this model.

Firstly, data object are defined, implemented and exchanged between process: [Ticket](LINK), that contains all informations about Ticket and [User](LINK), who includes all data about the User, necessary for the purpose of the process, to be also stored in the Database.

In order to store data permanently, a simple Database is defined and implemented via the DBMS [JsonDB](LINK). All Tickets and Users are stored in a database in form of json file, so that an history of executions is always available and a mechanism of activate, extends and deactivate users is permitted.

## <ins> Worker </ins>

![newCollaborator](https://user-images.githubusercontent.com/50413337/174569282-10ae7a83-3b94-4305-ae3f-0108f3069ff2.png)

## <ins> Improvement </ins>

![Screenshot 2022-06-18 at 11 58 46](https://user-images.githubusercontent.com/50413337/174432753-fe2890d0-0785-4edc-8ffb-dde1229c15fc.png)

The idea behind this improvement is based on the fact that most of the user tasks performed are easily replaceable by service tasks.\
The initial user of the Mgrs dept will only have to open the ticket with the necessary information and indicate a collaboration role defined by the IT department, which then allows the second process to identify which profiles to give access to the new collaborator.\
In this way, 5 user tasks are not used but only service tasks, reducing the workload for the IT department, saving time and obviously money.


