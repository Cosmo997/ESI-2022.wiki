## The main interactions

This section describes what the main interactions are between the previously described groups of people to carry on one or more of the process.

# Employees

## <ins> New Employee </ins>

**HR Dept**

> 1. Collects all the necessary personal data from the new employee.
> 2. Generates (from a good old papermade Employee registry) the Employee ID (aka "Matricola").
> 3. Creates a new entry in the HR System.
> 4. Sends an Email to the IT department containing all the needed information.

**IT Dept**

> 1. Creates a new user in the User Management system.
> 2. Based on the initial Department the employee is assigned to, IT creates profiles in all the relevant applications.
> 3. Notifies credentials to the new employee

## <ins> Employee Department transfer </ins>

**HR Dept**
> 1. Records the new position in the HR system
> 2. Opens a ticket on the IT's Help Desk system asking to enable the Employee to the new role.

**IT Dept**

> 1. Based on the new Department generates profiles in the relevant applications - Notifies the new assignments to the employee and to the HR Dept
End of employment relationship

**HR Dept**

> 1. Records the resignment in the HR system
> 2. Sends an email to IT and Administration Dept. communicating the date an employment relationship will end.

**IT Dept**

> 1. Deactivates the user in each of the systems involved.



# External Collaborators

## <ins> New External Collaborators </ins>

**Dept Mgrs.**

> 1. Opens a ticket on the IT's Help Desk system asking for the creation of the new Collaborator, providing minimal information about the new entry.

**IT Dept.**

> 1. Creates a new user in the User Management system, giving an "Account end" date, based on the estimated completion date given by the Dept Mgrs.
> 2. Based on the collaborator role (as communicated by the Dept Mgrs), IT creates profiles in all the relevant applications.
> 3.Notifies credentials to the new collaborator - Closes the Help Desk ticket


## <ins> External collaborator End Date Extension or "reactivation" </ins>

This happens when the Dept Mgrs estimated end of collaboration date is reached and the collaborator still needs access to the system (End Date Extension) or if an existing External Collaborator starts a new collaboration.

**Dept Mgrs., or the external collaborator**
> 1. Opens a ticket on the IT's Help Desk system asking for the extension of the period of collaboration, or the reactivation of a previously started collaboration period.

**IT Dept.**
> 1. Extends the "Account End" date in the User Management system


## <ins> External Collaborator end of collaboration relationships </ins>

_This flow is not formally implemented in the enterprise. When the User Management System’s "Account End" is reached, most of the systems won't allow access anymore to the collaborator._

# Suppliers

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

## <ins> End of supplier relationships </ins>

_This flow is actually not implemented in the enterprise. Simply the supplier will not have any new orders in the Supplier Self Service System._

# Customers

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

