# 10. Quality Measurements

To examine the quality of our code, we decided to use static analysis tools, namely SonarQube. SonarQube is able to measure many different metrics that pertain to our project and accommodate all the languages we are using unlike other tools. Unfortunately, as we are using the free version of SonarQube, we will not have access to the results saved as a PDF so the results will be made available through our Code Quality Metrics document in which we will manually update with the results. 
Unfortunately, the other tool that we planned on using, SciTools Understand, is no longer free as the free trial license has expired. Given the price of obtaining a single license, it is no longer a valid option for our team. At this time we are looking for potential alternatives for Understand as it complemented SonarQube well by looking at different metrics.
As the first two sprints were setting up the environments, learning the languages and implementing CRUD features, only the last sprint of this release will be evaluated and the results will be the basis on how progress in the future is measured. The current results of SonarQube seem much worse than they actually are due to the HTML and CSS code being evaluated as if it was code written in a programming language rather than a markup language.  
As of now, two commits have been done to improve code quality, one to remove commented code and the other was to decouple components. 
https://github.com/purplesmurf1998/Autotracks/pull/12/commits/7c6f050201a9a48d29c7e9e36efd802c2bf361b0 
https://github.com/purplesmurf1998/Autotracks/commit/7dc34d56f9ab4e1bd46c7ec4ac193bf9aa728eb6

## Size
The project consists of 46 thousand lines of code, of which 23 thousand are CSS/HTML, 21 thousand is JavaScript and 2.3 thousand is Python. The majority of this code is from prebuilt HTML pages. The most important of the three languages is Python for this metric as it is the primary language for the back end of our system.

## Duplication
As there is a large amount of generated HTML/CSS code, there is quite a large amount of duplicated code. Our project has a duplication percentage of 42.10% (26 thousand lines and 31 blocks). This number will decrease slowly as the percentage of HTML/CSS code is reduced.

## Complexity
SonarQube judges complexity in two ways, cyclomatic and cognitive. The former is how many branches there are in the code and the latter is how complex the code is. As of now they are 7,300 and 11,763 respectively. These two values seem high, but they are also inflated and have no point of reference to compare to.

## Technical Debt
Technical Debt is defined as the cost of doing work quickly to release a product, with the cost being time spent later to fix it. As of now, SonarQube estimates that it would take 1 day and 4 hours to eliminate all the technical debt, which is not a significant amount compared to the size of the project.

## Security Vulnerabilities
According to SonarQube there is not a single security vulnerability in our code. This is largely due to our utilization of the MEVN’s stack innate security handling. By being able to use their libraries, we avoided writing code that may include ways to access hidden data.

## Coupling and Cohesion
Unfortunately, SonarQube does not check for coupling or cohesion, which is why we intended to use Understand. At the moment we have no numerical data for these two metrics but our team has already started to look at the code to see if coupling can be reduced.

## Documentation and Code Conventions
As with coupling and cohesion, SonarQube does not provide metrics to measure the quality of our documentation and if we are following code conventions. However, it will include some of the code conventions violations in the code smells section, which will be used for our code refactoring.
