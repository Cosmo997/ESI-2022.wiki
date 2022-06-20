## <ins> End of employment relationship </ins>

**HR Dept**

> 1. Records the resignment in the HR system
> 2. Sends an email to IT and Administration Dept. communicating the date an employment relationship will end.

**IT Dept**

> 1. Deactivates the user in each of the systems involved.

## BPMN Model

![Screenshot 2022-06-19 at 11 00 16](https://user-images.githubusercontent.com/50413337/174473552-ef3ef82f-3c60-40f8-9fd3-cad4b771b591.png)

## Description

This diagram is made by three different pools identified as: 
1. **Administration Dept**
2. **HR Dept**
3. **IT Dept**

The main process starts from the HR Dept when an Employee reach the date of relationship, now the HR records the resignment in the HR system with the User Task and then notify the IT Dept that the end_date is reached, by adding in the process variables the _employee_id_ that must be deactivate.
When the IT Dept receive the message, the UserTask **Deactivate User in each System** starts and the Employee status _isActive_ change from _true_ to _false_

The notification about the deactivating process of an Employee is sent also to the Administration Dept.

## Worker

![deleteEmployee](https://user-images.githubusercontent.com/50413337/174570302-c9b8ea00-42e3-4fc2-8aba-5d59cd0a1397.png)

## Improvements

![Screenshot 2022-06-19 at 11 02 08](https://user-images.githubusercontent.com/50413337/174473574-47dd0bcb-8754-4796-89f1-8f06a2e7c6e3.png)

In this improvement we added the Help Desk System in the process to have a better communication between parts, we excluded all the user tasks in the IT Dept changing them in service tasks. We also exclude the Administration Dept that can be notified eventually throw the Help Desk System when the ticket is closed.
