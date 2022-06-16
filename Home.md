# Welcome to the ESI-2022 wiki!

## Project specification

Main target of the project is to demonstrate the advantages of a BPMN Engine in the enterprise
to carry on and track most of the repetitive tasks and processes happening in the organization.

The scope of this section of the project is:
* Model the actual interactions (as described in this document) between the involved
groups of people in the “User Life Cycle Process” in a BPMN 2.0 format, including
information moving between involved groups of people.
* Propose one or more versions of the model with some automation included, meaning
with some Manual Task converted to Service Tasks, explaining how the process
should change, if needed, and how the automated task should be implemented.
* Optionally providing one or more implementations of some of the service tasks identified by the optimization step. Implementations should focus on the Active
Directory system first, then moving on the Intranet System.

## Tools and processes.

BPMN diagrams and implementation should be produced using the Camunda platform, comprising the Camunda Engine Community Edition and the Camunda Modeler.

Examples of the messages exchanged between the systems will be provided, and all enterprise systems interactions, will be represented in the form of c# interfaces, that can be either implemented on a test system or entirely mocked.

Realization of the project can be executed remotely, outside the enterprise but regular meetings to analyze project progresses are required, every two weeks.
An email channel with the project tutors inside the company will be available at any time.

## Involved groups of people

* Internal Collaborators (Employees): People owning a regular employment relationship, with regular payroll and all the bureaucracy involved. They are usually employed in a single Department, but multi-department roles exists in the company.

* External Collaborators: People collaborating with the company by means of a non regular basis, either via fixed time contracts, or on a per project basis. Several types of External collaborators may exist.

     * Shopfloor collaborators: They help in "physical" parts of the project, by assembling, testing, disassembling and prepare for shipping the machines produced by the company. They are usually hired for a period of time and can be assigned to any project during this period of time.
     * Project collaborators: Hired to realize all or parts of a single project. They are hired on a per project basis, and tend to spend lot of time within our company during the execution of their duties. They may be self-employed or part of a company. We must keep track of both the hiring company and the person.
     * Internships and students: In the company for a period of time usually to collaborate or to carry out projects. They are usually followed by a tutor. Which also must be assigned.
     * Subcontractors: Hired to realize all or parts of a project. They are hired on a per project basis, but unlike the Project Collaborators, they usually work at their workplaces.
     * Consultants: Hired for a period of time. Usually they bring "high level" knowledge based on their experience in one or more fields of competence.

* Suppliers: People or companies selling services or goods. They often need to use some of our systems to track information about orders prices and timings, so they must be tracked and authenticated.

* Customers: People or companies commissioning some kind of service or product to our Enterprise. They often need to collaborate strictly with the design teams of the projects, so often they need to share planning and documents of any type. The relationship lasts at least for the commissioned product duration, but can be extended if needed.

* HR Department: Is the department in charge of carrying out all of the HR activities from recruiting to resignment.

* Administration Department: Is the department in charge of all contract details, payroll related activities, and fiscal requirements.

* Department Managers: Persons in charge of organizing work in the department. They often collaborate with HR to organize job rotations, and assign roles to department members.

* IT Department: Provides access to enterprise applications by assigning roles and permissions to the users.

## Involved systems 

* HR System: It's the software owning most of the information about people involved with the company.

* Payroll System: It's the software in charge of managing employee payrolls.

* Loccioni Desktop: The portal for many of the internal applications (both commercial
and internal).

* ERP System: Is the main ERP for the company. It has many functions and modules and often requires "fine grained" access management.

* User Management System: The main storage for users credentials. Many other applications rely on this system to authenticate users. It is the place where users are created, enabled, disabled, and roles granted or revoked to users.

* Document System: It is the main Document repository for the enterprise. Used throughout 
the enterprise and outside also.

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

