This document is designed to demonstrate how to use and run the application

### Running the application
* follow the steps in the [deployment document](https://github.com/mikeirvingjr/CS690-TripPlannerProject/wiki/Deployment-Document)

### Using the application
* System will first display the main menu

![image](https://github.com/user-attachments/assets/07bb85b5-181a-44e2-9e78-a66b7837a887)

#### Creating a budget
* menu item: ALLOCATE BUDGET
  * System will display current budget
  * System will prompt for new budget

![image](https://github.com/user-attachments/assets/0572d37d-3df5-40da-9913-ef7e0cc81458)

#### Creating a trip
* menu item: ADD TRIP

![image](https://github.com/user-attachments/assets/10db539a-d55a-4cca-b017-c71d24a40777)

* System will prompt user for trip information

![image](https://github.com/user-attachments/assets/93493340-ada9-4b3c-85c1-8e14ba6dd1aa)


* Once all data is entered system will display trip and allow user to enter trip items

![image](https://github.com/user-attachments/assets/c2122521-77a8-4366-9824-19eaf6b63fbe)


* Once user selects *DONE*, the system will save the trip to a file.

#### Adding items to trip
* menu item: ADD ITEM

![image](https://github.com/user-attachments/assets/de9abb84-aaf6-458d-9604-66eb6f7b84ff)

* System will prompt user for item information

![image](https://github.com/user-attachments/assets/6fe0239b-fe66-4eba-ab96-50126b5d99b9)

* Note: Item type has a few choices to enter. User will be able to select one.

![image](https://github.com/user-attachments/assets/2d79dede-4b7a-46ff-ad64-bb8fbf5c52d4)


* Note: Items can also track the duration and have a few choices of the value.

![image](https://github.com/user-attachments/assets/23e1feba-fff6-4272-9257-28c71174658f)

* Once the item is entered, the system will save the trip and newly created item to a file.

![image](https://github.com/user-attachments/assets/ff81bef3-2265-44fd-9eac-597f61bc2c54)

* The trip and all of its items will be on display.
* The user can continue to add, remove, or edit items until the *DONE* button is hit to exit from the existing trip.

Note: The system tracks the total cost of the trip against the budget and the total cost as well as the bars will turn a special color for the following conditions
  * Within Budget: $${\color{green}Green}$$
  * Budget almost exeeded: $${\color{yellow}Yellow}$$
  * Over budget: $${\color{red}Red}$$

#### Editing an existing trip $${\color{red}UPDATED}$$
* menu item: EDIT TRIPS

![image](https://github.com/user-attachments/assets/401e3ad7-4dcd-4807-9eec-22e39e7c7c0b)

* System will display all existing trips 

![image](https://github.com/user-attachments/assets/2f45f6e7-1622-4a06-a092-903d54c041e4)

NOTE: users now have the ability to cancel if no changes are desired

![image](https://github.com/user-attachments/assets/1a0710c6-e3a5-4974-ad43-a3a725880f00)

* Selecting a trip will take it into editing mode

* Here you can change the values of the existing trip (or hit the ENTER key to keep the existing information the same)
   * Once all the trip information is saved, the system will enter the item mode where the user can add, edit, or remove items
   
![image](https://github.com/user-attachments/assets/9a39c132-713c-45c8-8496-e9858eccd21c)

Note: As of v1.2, the system adds a new menu item EDIT DETAILS which will allow the user to edit the existing trip information.

![image](https://github.com/user-attachments/assets/52f61d11-9e7f-41db-9d9e-0744f5779e3a)

#### Editing existing items on trip $${\color{red}UPDATED}$$

* menu item: EDIT ITEMS

![image](https://github.com/user-attachments/assets/d8bdccc1-d214-40c7-b8c1-289331272bbc)

The system will display the names of the existing items on the trip.
The user will be able to select which item to edit

![image](https://github.com/user-attachments/assets/75727f0b-e614-4300-a864-dd2b4856d024)

In this mode, the user can edit the trip item information or press ENTER to use the previous values

![image](https://github.com/user-attachments/assets/af900caa-7c21-46f5-b7fd-76ea7e4f794f)

Once all the information has been entered, the system will save the item and the trip to a file.

Note: The system will now remember the selection of the item type and duration type when editing (the selected choice will appear first)

![image](https://github.com/user-attachments/assets/15010f37-6a75-4562-b09b-6167b3bceeef)

![image](https://github.com/user-attachments/assets/8315808c-40ec-46a0-a1a7-601e98af2810)

#### Removing items from trip $${\color{red}UPDATED}$$
* menu item: REMOVE ITEMS

![image](https://github.com/user-attachments/assets/8b463398-5320-4891-9064-d2126d8e8b2a)

NOTE: users now have the ability to Cancel if no changes are desired
![image](https://github.com/user-attachments/assets/00fd73f2-e02b-4b47-8458-234afc18838b)

Here the user is able to bulk select as many items as they want to remove from a trip

![image](https://github.com/user-attachments/assets/8a81014a-ebef-439a-a7bf-03478990d3db)

#### Analyzing trips $${\color{red}NEW}$$
* menu item ANALYZE TRIPS

![image](https://github.com/user-attachments/assets/b56b80d9-9c3e-4516-ae3c-8c2ae0a61f23)

Here the user is able to see a graphical breakdown of the budget in relation of the trip

![image](https://github.com/user-attachments/assets/506f2273-ed5d-4fc1-a194-f48413c6f469)

Once the trip is selected, the analysis begins

![image](https://github.com/user-attachments/assets/c33fb9a6-3e05-4a8b-bd3e-6a5b51b9a22b)

Note: The system tracks the total cost of the trip against the budget and the total cost will turn a special color for the following conditions
  * Within Budget: $${\color{green}Green}$$
  * Budget almost exceeded: $${\color{yellow}Yellow}$$
  * Over budget: $${\color{red}Red}$$

Note: As of v1.2, the system will allow a user to analyze a single trip within the edit trips menu

![image](https://github.com/user-attachments/assets/0fda8f64-78fd-4bea-95a0-34745a211213)

Here is an example of the single analyzer

![image](https://github.com/user-attachments/assets/acd69e15-0ea2-4b90-b054-a01e0dcc9e81)

#### Comparing trips $${\color{red}NEW}$$
* menu item COMPARE TRIPS

![image](https://github.com/user-attachments/assets/a4b1bc9b-440e-4733-91c0-a4d4cb65d957)

Here the user is able to select one or more trips to compare

![image](https://github.com/user-attachments/assets/86f643ed-16aa-407e-9c7a-90ee5a752913)

The system will display the analyzed results trip by trip

Trip 1

![image](https://github.com/user-attachments/assets/095aaad1-4c47-432a-a899-d3241532db74)

Trip 2

![image](https://github.com/user-attachments/assets/acd69e15-0ea2-4b90-b054-a01e0dcc9e81)


Next, the system will show the comparative results and inform the user of the best trip


![image](https://github.com/user-attachments/assets/2187d3b0-8b12-4cf7-a616-71c2cace87ad)


Note: If there is a tie, or the user has compared a single trip, the results will be inconclusive

### Quitting the application
* CTRL + C
* menu item: QUIT on main screen
