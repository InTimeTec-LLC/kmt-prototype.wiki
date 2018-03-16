The technology decisions we make need to enable development teams to work efficiently and enable services to scale easily and cost-effectively. Our choices for hosting infrastructure, databases, software frameworks, programming languages and the rest of the technology stack should seek to avoid vendor lock-in and match what successful modern consumer and enterprise software companies would choose today. In particular, digital services teams should consider using open source, cloud-based, and commodity solutions across the technology stack, because of their widespread adoption and support by successful consumer and enterprise technology companies in the private sector.
(We need to document how we addressed the things mentioned above)

# Checklist 

* Choose software frameworks that are commonly used by private-sector companies creating similar services.  
* Whenever possible, ensure that software can be deployed on a variety of commodity hardware types.  
* Ensure that each project has clear, understandable instructions for setting up a local development environment, and that team members can be quickly added or removed from projects.  
* Consider open source software solutions at every layer of the stack.

# Key Questions  

**1. What is your development stack and why did you choose it?**

We have chosen the following technology stack for development of application, as these are open source technologies and popular.
* Front End: Angular JS, Jasmine with Karma 
* Back End/API Server: Spring, Hibernate, MongoDB, JUnit
* Infrastructure: Jenkins, Docker, Shell script

**2. Which databases are you using and why did you choose them?**
* We have chose to use MongoDB as its a new and not a relational DB. For large set of knowledge articles it will be faster to search and retrieve the data with MongoDB.

**3. How long does it take for a new team member to start developing?**
* If a new team member is well versed with the technology stack chosen for development. He/she will be able to ramp up in less than a day. 
