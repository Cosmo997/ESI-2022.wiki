
<div align="center">

![Screenshot 2022-06-19 at 11 26 25](https://user-images.githubusercontent.com/50413337/174474408-c663fd71-4b9b-4666-ab18-d57b6a118e26.png)

</div>

This is a stand alone process used as **Call Activity** on processes every time e new user is created. It takes in input a _end_date_ and the _user_id_ from the Process Variables that must be deactivated.

<div align="center">

![Screenshot 2022-06-20 at 17 50 44](https://user-images.githubusercontent.com/45004856/174639191-ebbcbbab-7e9d-40af-8c2f-3a1967671656.png)

</div>

Once the timer reach the end date, the **Deactivate Account** Service Task starts, and the user associated to that id is deactivated from the UserManagmentDatabase by updating the **isActive** field from <ins> true </ins> to <ins> false </ins>

