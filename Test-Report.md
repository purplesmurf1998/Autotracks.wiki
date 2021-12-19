# 6. Testing Plan and Report

## 6.1 Unit Testing

The app followed the MVC pattern design and it was aimed to have a test coverage over 70% for the controller methods. The unit testing frameworks that were used are Mocha, Chai, and Chai-http. The code makes API calls to achieve certain purposes such as the following:
Creating admin/user/dealership instance
Refusing to create a duplicate admin instance 
Fetching admin/user/dealership instance/s
Fetching  admin/user instance filtered with select/populate
Updating admin/user/dealership names.
Deleting admin/user/dealership instance
Signing admin/user in/out
Verifying admin/user tokens upon signing in
The tests that were carried out tested all the API calls of the aforementioned features. The total tests were 18 tests. They all pass as demonstrated in the screenshot below:




## 6.2 Test code coverage

The goal was to achieve over 70% statement test coverage for the controller’s methods. However, the test coverage report shows the following results:

As shown above, the controller’s methods had over 81.48% for statements coverage, 52.5% for branch coverage and 100% for functions coverage. The objective of this release was met, nevertheless, it was noticed that the branch coverage had a low percentage. The goal for the next release is to enhance branch testing and achieve over 60% coverage at least.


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

