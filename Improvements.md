*The main target of the project is to demonstrate the advantages of a BPMN Engine in the enterprise to carry on and track most of the repetitive tasks and processes happening in the organization.*

At the beginning we search for the ripetitive task and processes and the resault was:

- Most of the task in the IT dept are can be done easly from service task
- Some messages can be sended from service task without user intervention
- Some confermation message are useless beacause the data that they transport can be passed throw the Help Desk.

We solved this redoundancy replacing most of the user task done by de IT Dept with service task.

Another problem that the customer told us concerns the use of the resource from the token and asks to avoid having tokens inside the camunda engine if there are no processes running.

The solution that we tought to solve this problems is the deactivation DB and the deactivation procedure:

## Deactivation DB 

The deactivation DB is a Database that contains the accounts that has to be closed or deactivated divided for month.
Every time a Loccioni user it's created the identifier is added in this DB under the month that the user has to be deleted, in this way when that month the deactivation procedure starts that user will be deleted.

## Deactivation procedure 
The deactivation procedure is a process that start once a month, deactive all the user that are saved for this month and send a notification to the account deactivated to warn the user that the account doesen't work anymore.

![Screenshot 2022-06-18 at 16 25 35](https://user-images.githubusercontent.com/50413337/174442827-2c53bb2e-5579-4de0-a757-0d9512a6678c.png)
