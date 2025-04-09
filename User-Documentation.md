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

### Creating a trip
* menu item: ADD TRIP

![image](https://github.com/user-attachments/assets/10db539a-d55a-4cca-b017-c71d24a40777)

* System will prompt user for trip information

![image](https://github.com/user-attachments/assets/93493340-ada9-4b3c-85c1-8e14ba6dd1aa)


* Once all data is entered system will display trip and allow user to enter trip items

![image](https://github.com/user-attachments/assets/c2122521-77a8-4366-9824-19eaf6b63fbe)


* Once user selects *DONE*, the system will save the trip to a file.

### Adding items to trip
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

### Editing an existing trip

### Editing existing items on trip

### Removing items from trip