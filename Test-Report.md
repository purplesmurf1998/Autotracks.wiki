# 6. Testing Plan and Report

## 6.1 Unit Testing

The app followed the MVC pattern design and it was aimed to have a test coverage over 70% for the controller methods. The unit testing frameworks that were used are Mocha, Chai, and Chai-http. The code makes API calls to achieve certain purposes.

A detailed overview of the unit tests that were carried out are provided in [this](https://docs.google.com/spreadsheets/d/17OnN27DSSX3boFbyEiuHy18RSRhNzSnsEhcJTfJe1qQ/edit?usp=sharing) google sheet

### Sprint 5
The tests that were carried out tested the success/error scenarios of all the API calls. The total tests are 45 tests. They all pass as demonstrated in the screenshot below:

![unit_test](https://cdn.discordapp.com/attachments/867254314774691844/922233017697726505/unknown.png)

### Sprint 6
![unit_test](https://cdn.discordapp.com/attachments/867254314774691844/937049535270768680/unknown.png)

### Sprint 9
![unit_test](https://user-images.githubusercontent.com/44450682/161400998-b55535d7-f88b-4369-bf41-c2870adf9ba7.png)


## 6.2 Test code coverage

The goal was to achieve over 70% statement & branch test coverage for the controller’s methods. The test coverage report is shown below:

### Sprint 5

![coverage report](https://cdn.discordapp.com/attachments/867254314774691844/922257510738579456/unknown.png)

![coverage report #2](https://cdn.discordapp.com/attachments/867254314774691844/922257608562319400/unknown.png)

### Sprint 6
![coverage report](https://cdn.discordapp.com/attachments/867254314774691844/927274190409707530/unknown.png)

![coverage report #2](https://cdn.discordapp.com/attachments/867254314774691844/927274247624200252/unknown.png)

### Sprint 7
![coverage report](https://user-images.githubusercontent.com/44450682/161400895-4061039c-53e5-4ae1-bde5-2490378ab501.png)

![coverage report #2](https://user-images.githubusercontent.com/44450682/161400910-9072afcd-9ec1-4804-8a92-0e3a50dee6a2.png)

### Sprint 9
![coverage report](https://user-images.githubusercontent.com/44450682/161400969-d22f2648-4a31-433a-998c-35b51e295631.png)
![coverage report #2](https://user-images.githubusercontent.com/44450682/161400974-5ffd618b-de54-474a-804a-7c605846cd31.png)


## 6.3 Acceptance Testing
The acceptance tests were designed based on the most prominent user stories for this release. 9 issues were created in github with the label “acceptance-test” and the milestone “Release 1 Acceptance Tests”. Each acceptance test had a list of criteria that needed to pass and be addressed by the Product Owner. The product owner tested the user stories by following the criteria that were specified. The Product Owner had to validate and approve all the criteria for each user story. The product owner signed off on all the acceptance tests that were prepared for this release.
Below is a link to the the acceptance tests in github:
https://github.com/purplesmurf1998/Autotracks/issues
Below is a screenshot demonstrating an acceptance test with its criteria listed. It also shows the product owner comment specifying that the test is passed:


## 6.4 System Tests

The automation tool that was used to develop the system tests is called Cypress. Cypress is a purely JavaScript-based front end testing tool built for the modern web. Cypress is a more developer-friendly tool that uses a unique DOM manipulation technique and operates directly in the browser. A system test was created for each acceptance test. Acceptance tests were based on the most prominent user stories.
The features that were tested are the following:
US-1: Register Admin
US-2: Log in User
US-3: Log out User
US-4: Create Dealership
US-5: View Dealerships
US-6: Create User
US-7: View Users
US-8: Modify Dealership
US-9: Modify User
An extensive documentation is written in Github Wiki, along with gifs demonstrating the systems tests on the aforementioned features.
Link to wiki: https://github.com/purplesmurf1998/Autotracks/wiki/Acceptance-Tests-GIFs

