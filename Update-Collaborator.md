## <ins> External collaborator End Date Extension or "reactivation" </ins>

This happens when the Dept Mgrs estimated end of collaboration date is reached and the collaborator still needs access to the system (End Date Extension) or if an existing External Collaborator starts a new collaboration.

**Dept Mgrs., or the external collaborator**
> 1. Opens a ticket on the IT's Help Desk system asking for the extension of the period of collaboration, or the reactivation of a previously started collaboration period.

**IT Dept.**
> 1. Extends the "Account End" date in the User Management system

## BPMN Model

<img width="947" alt="Screenshot 2022-06-18 at 11 28 30" src="https://user-images.githubusercontent.com/45004856/174431636-87e00c23-99e3-4260-bea0-9f2fd5f58555.png">

## Description

In this diagram we used one black box representing the Help Desk System and two pools representing the Dept Mgrs and the IT Dept.
The first process starting is the Dept Mgrs one, that make the user choise what kind of operation want and a ticket is opened with that decision and the ID of the collaborator throw a message sended to IT Dept.
In the IT Dept the ticket notification make the process start and a user check the ticket content and the next operation is done based on the variables inside the ticket.
If the operation is the reactivation, the account, now disabled, is reactivated and the collaboratore can use it again otherwise if the operation is to extend the account duration, the DB is updated and the account will expire on the new date added.


## <ins> Worker </ins>

![updateCollaborator](https://user-images.githubusercontent.com/50413337/174569539-80855032-680e-457c-9568-4eba87cff8e3.png)

## Improvement

![Screenshot 2022-06-18 at 15 18 32](https://user-images.githubusercontent.com/50413337/174439486-06c88550-3ca2-4c92-b2ae-d51076440409.png)


Like other improvement the idea is based on exclude the IT department from this process, all the work that they had to do, is replaced by this  4 service task that can be done inside the same script.
At the beginning the External collaborator or the Dept Mgrs open a ticket that ask for an update with the needed information inside the ticket, then if it's a date extension the service task update the deactivation db, or if it's a "reactivation" they will update the account in the User Management System and add the account in the [deactivation DB](https://github.com/Cosmo997/ESI-2022/wiki/Improvements#deactivation-db).

 