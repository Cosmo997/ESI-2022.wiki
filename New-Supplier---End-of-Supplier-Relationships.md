## <ins> New supplier creation </ins>

**Dept. Mgrs (Usually Purchase Dept. Mgr)**

> 1. Creates the supplier on the ERP System
> 2. Opens a ticket on the IT's Help Desk system asking to enable the created supplier to access the relevant applications.
> 3. Notify credentials to the supplier once the user has been created.

**IT Dept.**

> 1. Creates an entry in the Intranet Application (not the Active Directory!), usually for the supplier company, and not for the single person.
> 2. Assigns relevant roles to the account
> 3. Closes the Ticket.
> 4. Notify credentials to the Dept. Mgr.

## BPMN Model

![Screenshot 2022-06-19 at 11 18 45](https://user-images.githubusercontent.com/50413337/174474141-419a67dc-0a55-414e-9c9f-97f453f0fb32.png)

## Description

In this diagram we used two black boxes to represent the help desk system and the new collaborator while we have represented the Administration Dept and the IT Dept across two pools.

The first process to start is the Administration Dept one, where the **Collect Supplier Information** _User Task_ ask to insert the relevant information about the new supplier used in the next task to create e new instance of Supplier and save it in the ERP System DB.

After that the Open Ticket task is called, the HelpDeskSystem receive the message, notify the IT Debt about it and await to the close ticket with the **correlation message**.

When the IT Department receive the notification from the HelpDesk, the user task Create an Entry for supplier company show the information present in the Process Variables and next, which roles the new supplier will have. Then, the close ticket task is called and the new credential generated are sent to the Administrator, who is await the credential to send it to the Supplier (Company).

## Worker

![NewSupplier](https://user-images.githubusercontent.com/50413337/174570679-b8a0143e-d87e-476b-bc34-79010ec5f4ff.png)


## Improvements

![Screenshot 2022-06-19 at 11 19 38](https://user-images.githubusercontent.com/50413337/174474173-af40c6b5-4974-4df0-bef5-f18512e73638.png)

In this improvement we changed all the user tasks in the IT dept with service tasks, reducing the time that the department have to spent doing this activity. We also removed an useless message from the IT to the administration dept since the Help Desk System notifies the ticket owner when the ticket is closed.

## <ins> End of supplier relationships </ins>

_This flow is actually not implemented in the enterprise. Simply the supplier will not have any new orders in the Supplier Self Service System._
