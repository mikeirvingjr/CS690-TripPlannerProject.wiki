Welcome to the CS690-TripPlannerProject wiki!

### Business Requirements
We create software that will help track trips and expenses.  The system should be capable of consolidating all expenses and date information into one place and also able to compare various trips to demonstrate how much money is needed for funding.

### Use Cases
* UC1: Collect User Information
  * FR1-1: User shall enter information such as name and email address and password
  * FR1-2: The system will store information so user can retrieve trip data from another device
* UC2: Create a Trip
  * FR2-1: User can create a Budget
  * FR2-2: User will enter Trip information such as name, destination, start date and end date
  * FR2-3: The system will store trip information in a persistent way associated with user
* UC3: Add Trip Itinerary Item
  * FR3-1: User will enter Item information such as name, destination, start date, duration, cost
  * FR3-2: User can add an Item type [Flight, Excursion, Meal, Accommodation]
  * FR3-3: User can attach Item to an existing Trip or keep standalone as a suggestion
  * FR3-4: The system will deduct the cost of the Item from the attached Trip budget
  * FR3-5: The system shall store the Item data in a persistent way associated with the user and trip
* UC4: Compare Trips
  * FR4-1: User selects multiple trips to compare
  * FR4-2: The system compares trips and returns results