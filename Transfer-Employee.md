## <ins> Employee Department transfer </ins>

**HR Dept**
> 1. Records the new position in the HR system
> 2. Opens a ticket on the IT's Help Desk system asking to enable the Employee to the new role.

**IT Dept**

> 1. Based on the new Department generates profiles in the relevant applications - Notifies the new assignments to the employee and to the HR Dept

## BPMN Model

![Screenshot 2022-06-19 at 10 55 39](https://user-images.githubusercontent.com/50413337/174473350-ae7726dc-a048-414b-ba02-9807807747a9.png)

## Description

In this diagram we used two black boxes to represent the help desk system and the employee who need to be transferred, while we have represented the IT dept and the HR dept across two pools.

The first process to start is the HR Dept where the new position is recordered on the HR System and then a ticket is opened with the relevant information inside.

Now the help desk notify the IT Debt that an Employee need to be transferred and await to a close ticket message.
The IT Dept now can create the profiles in all relevant application needed and then close the ticket, notify the new assignments to the employee and notify the new assignments to the HR, that is awaiting for two different message, the closing ticket and the new assignments message. When the HR Dept receive both, the transfer process is completed 

The exchange of data between participants and processes is implemented in Camunda via [Message Correlation](https://github.com/Cosmo997/ESI-2022/wiki/LINK).

## Worker

![transferEmployee](https://user-images.githubusercontent.com/50413337/174570046-b89e3a55-a52d-406b-a913-bd0c0cf5ac7e.png)

## Improvements

![Screenshot 2022-06-19 at 10 56 53](https://user-images.githubusercontent.com/50413337/174473398-ccee3cec-a7b5-4404-ba7f-d2307c3938d5.png)

Like other improvements we convert the IT Dept user task in service task and we moved the confirmation from a message to the ticket body, in this way we saved resources and time and the HR dept has the result of the operation.
