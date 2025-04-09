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

Note: The system tracks the total cost of the trip against the budget and the total cost will turn a special color for the following conditions
  * Within Budget: $${\color{green}Green}$$
  * Budget almost exeeded: $${\color{yellow}Yellow}$$
  * Over budget: $${\color{red}Red}$$

#### Editing an existing trip
* menu item: EDIT TRIPS

![image](https://github.com/user-attachments/assets/401e3ad7-4dcd-4807-9eec-22e39e7c7c0b)

* System will display all existing trips 

![image](https://github.com/user-attachments/assets/2f45f6e7-1622-4a06-a092-903d54c041e4)

* Selecting a trip will take it into editing mode

* Here you can change the values of the existing trip (or hit the ENTER key to keep the existing information the same)
   * Once all the trip information is saved, the system will enter the item mode where the user can add, edit, or remove items

![image](https://github.com/user-attachments/assets/9a39c132-713c-45c8-8496-e9858eccd21c)

#### Editing existing items on trip

* menu item: EDIT ITEMS

![image](https://github.com/user-attachments/assets/d8bdccc1-d214-40c7-b8c1-289331272bbc)

The system will display the names of the existing items on the trip.
The user will be able to select which item to edit

![image](https://github.com/user-attachments/assets/75727f0b-e614-4300-a864-dd2b4856d024)

In this mode, the user can edit the trip item information or press ENTER to use the previous values

![image](https://github.com/user-attachments/assets/af900caa-7c21-46f5-b7fd-76ea7e4f794f)

Once all the information has been entered, the system will save the item and the trip to a file.

#### Removing items from trip
* menu item: REMOVE ITEMS

![image](https://github.com/user-attachments/assets/8b463398-5320-4891-9064-d2126d8e8b2a)


Here the user is able to bulk select as many items as they want to remove from a trip

![image](https://github.com/user-attachments/assets/8a81014a-ebef-439a-a7bf-03478990d3db)

### Quitting the application
* CTRL + C
* menu item: QUIT on main screen
