## <ins> New customer creation </ins>

**Dept. Mgrs**

> 1. Opens a ticket on the IT's Help Desk system asking to enable some customer representative (person, not company) to access relevant applications, and the maximum date the systems will be available to the customer.

**IT Dept.**

> 1. Creates an entry in the User Management System, usually for the specific customer representative person, and not for the whole company.
> 2. Assigns relevant roles to the account in the relevant applications.
> 3. Closes the Ticket.
> 4. Notify credentials to the Dept. Mgr. and to the customer representative.

## <ins> End of Customer relationships </ins>

_This flow is actually not implemented in the company. Simply the customer representative account will expire after the “maximum date” specified by the requesting Department Mgr._

## BPMN Model

![Screenshot 2022-06-19 at 11 08 44](https://user-images.githubusercontent.com/50413337/174473825-3e9785f6-b522-48cf-bc24-84d186bad7ad.png)

## Description
In this diagram we use 3 black boxes to represent the Help Desk System, the Customer Representative and the Company, and two pool representing the IT Dept and the Dept Mgrs.
The first process starting is the Dept Mgrs one, where a user collect the customer information and open a ticket with them.
Then the IT Dept is activated with the message received from the Help Desk System and create the account for the customer and give him the access to the relevant application. A service task calculate the end date for the account and a call activity is called, starting the countdown for the account validity.
Then the ticket is closed and the Dept Mgrs receive the confirmation of the ticket and the credential for the new customer.


## Worker

![newCustomer](https://user-images.githubusercontent.com/50413337/174570493-ddea7456-4f17-40a3-b5a1-8e93043f9804.png)


## Improvements

![Screenshot 2022-06-19 at 11 10 07](https://user-images.githubusercontent.com/50413337/174473874-c2e63d0d-9a72-4038-a16e-5c6c6d08b2c4.png)

In this improvement, like others, we changed all the user tasks inside the IT Dept in service tasks and we also deleted a message from the IT dept since when a ticket is closed , the ticket owner receive a confirmation from the help desk system.