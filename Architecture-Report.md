# 4. Architecture

## 4.1 Overview of the architecture 

The adopted architectural style is the Client-Server model. It aligns with the usage standard of the MEVN stack. Express and Node make up the middle (application) tier. Express.js is a server-side web framework, and Node.js the popular and powerful JavaScript server platform. The MEVN architecture allows us to easily construct a 3-tier architecture (frontend, backend, database) entirely using JavaScript and JSON.

The top tier of the MEVN stack is Vue.js, the declarative JavaScript framework for creating dynamic client-side applications in HTML. Vue.js represents the Client model in the architectural style.
The next level down is the Express.js server-side framework, running inside a Node.js server. Express.js has powerful models for URL routing (matching an incoming URL with a server function), and handling HTTP requests and responses.
By making HTTP Requests from Vue.js front-end, we can connect to Express.js functions that power our application. Those functions in turn use MongoDB’s Node.js drivers, either via callbacks for using Promises, to access and update data in your MongoDB database. Express and Node represent the Server model in the architectural style.

## 4.2 Domain Model 
The domain model below represents a web of interconnected objects of the application. The diagram aims to facilitate the comprehension of the domain in question. Also, it attempts to describe the flow of information and events in the application. Since the application is designed for a car dealership, almost everything is connected to the Dealership object as seen below. This diagram was used as a reference throughout the development process to give a better idea of how objects should relate to each other.

Link to domain diagram:
https://drive.google.com/file/d/17mpPYH_xEU8Xe937wBuLlNfsgTnzq3oT/view?usp=sharing





## 4.3 Component Diagram 
This Component Diagram is a visual representation of the “big picture” of the system, with components themselves being representations of literal Vue components, Mongoose methods and Axios API calls. This also includes components which have yet to be implemented in code, such as the QR code system and the interactive map. Users of this system will have restricted access to the components listed in the “Application” section, matching their permissions assigned by the System Administrator.

Link to component diagram: https://docs.google.com/document/d/1nFF_wsAYDjZ3w6r9g0R8R9vwCHdIbI1NVoDE0cmUAUA/edit?usp=sharing

## 4.4 ER Diagram 

The application uses MongoDB for the database to persist data. MongoDB is a non-relational database. The design process of this ER Diagram followed the pattern for the domain model and enhanced it. The below diagram displays the models needed for the application to function, in addition to the fields that must be created for each model.

In future releases, the below diagram might be updated in case fields were added/removed, or if a new model is needed to better execute a certain functionality. 
 
Link to the ER Diagram: https://drive.google.com/file/d/17mpPYH_xEU8Xe937wBuLlNfsgTnzq3oT/view?usp=sharing

## 4.5 RESTful API Diagram 
The RESTful API diagram shows an overview of the routes and endpoints that are available for frontend consumption. Inside the “Representation / Messages” legend, we see the models being used in the API as well as the structure of the messages or response returned by the API. We’ve decided to have an authentication subroute for all authentication tasks such as signing in, logging out and verifying logged in users. This frees up the user routes so that they can focus on getting users with filtering, getting a specific user as well as the PUT, POST and DELETE requests. 
This structure lets us have a better format for the next endpoints that will follow in release 2. 

Link to RESTful API Diagram:
https://drive.google.com/file/d/1Rgaak6FnvWaVEwpXR57RCPWCINiXaMmC/view?usp=sharing 

## 4.6 Design Patterns

Gang of Four patterns:

1. Creational:
For the first release of our project, we are not using any creational design patterns. Since object creation is kept to a minimum and our focus was to make sure that our models were correct and that the API calls were working properly. In the future releases, we are considering implementing the singleton pattern to make sure that our classes only have one point of access to them by only having a single instance.
2. Structural:
Even though it is not truly considered a design pattern, the structure of our project is based on the MVC architecture. The MVC architecture is composed of three interconnected elements: The model, view, and controller.
The model is the main component of that pattern. In the case of our project, all of the models are stored in a model directory, inside of the backend directory. For the first release, we only have two models: Dealership and User. This model manages the data, logic and rules of our system.
The view is the representation of information. In our case, that would be everything included in the frontend directory. It renders the presentation of the model in a specific format.
The controller is the link between the model and the view.
The controllers we have for the first iteration of the project are the authController, which received input from the view and validates the authentication and registration of users, the dealershipController, which received input form the view and enables crud operation on the Dealership model, and the userController who does the same thing but for the User model.

3. Behavioral:
Chain-of-responsibility pattern: This pattern is very commonly used in Node.js. It creates a chain of receiving objects which try to fulfil a request. If a specific one can not process it, it just ignores it and passes it to the next one. Examples of this pattern can be found in our middleware directory, that is located in the backed directory. A chain of functions (middleware) are evaluating the request object and then decide whether they ignore it or process it. This pattern is widely used for ExpressJS.
Observer pattern: this pattern allows us to specify what kind of input we’re waiting for and wait until the input is provided. It is very useful when working with asynchronous calls, because getting the response from an external request can be considered a new input. This pattern is used a few times in each one of three controllers mentioned above.
 
Concurrency patterns:
Since our application is not currently dealing with CPU intensive computing, no concurrency patterns are currently being used. We also doubt that we are going to use any for this project.

Security patterns:
Security patterns have not yet been implemented for our project since we think it is too early to prioritize yet.

Framework-specific patterns:
The framework-specific pattern that is the most relevant for our project is MVC. It was briefly discussed above as a structural pattern.
The biggest advantage MVC brings to our team is a faster development process. Since we are a large team, it would be a waste of time to all be working on the same thing. With MVC, it is possible to work in parallel. We divided our team in multiple task forces that work on different components of the project.

Another advantage is that code duplication is very limited since the data and logic are separated from the display.
 
## 4.7 External libraries

The external libraries used are Chai, Chai-http, Mocha and NYC for testing. Chai is a BDD/TDD assertion library for node and the browser that can be paired with any javascript testing framework. Mocha is a JavaScript test framework running on Node.js and in the browser, for asynchronous testing. NYC is an npm package for getting stats about the test coverage working with Mocha. 

An alternative to Mocha that was researched is Jasmine. However, Jasmine has almost the same testing methods as Mocha and Chai provide. Also, Mocha and Chai are very well documented and are readily available on the web. There was not a preference to why Mocha and Chai were selected as opposed to Jasmine. It was mainly because tutorials and documentation on Mocha and Chai are easily accessible.

Cypress is used for system testing. A researched alternative was Nightwatch. Cypress is very different from Nightwatch. It uses its own API running through Electron whereas Nightwatch uses the more common WebDriver API. That means Cypress is able to do things WebDriver can't. Also, many articles recommend the usage of Cypress over Nightwatch because it is possible to edit the test code in the browser and instantly see it run as the code changes.

