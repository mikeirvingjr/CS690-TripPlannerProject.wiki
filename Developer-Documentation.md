This document will demonstrate how to replicate the development environment for this project.

### SDKs & Tools
* Install .NET SDK Version 8 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through your package manager from your operating system.
* Install Git from the official page [GIT](https://git-scm.com/) or through your package manager from your operating system.

### Clone the repository to your local drive
* Run the following command to clone
   * git clone https://github.com/mikeirvingjr/CS690-TripPlannerProject.git

### Testing
* CD into solution folder
  * cd TravelPlannerProject
* Run test command
  * dotnet test

### Running
* CD into project directory
  * cd TravelPlannerProject
  * cd TravelPlanner
  * dotnet run

### Development
* The repository is designed to protect the main branch. Please follow the commands below.
  * create a new branch
  * develop against newly created branch
  * test locally and test to see if passes
  * commit/push your changes
  * create a pull request

### Releases
* CD to solution directory
* dotnet publish
* zip up project files according to your operating system
* create a new release in GitHub with the appropriate version number and notes