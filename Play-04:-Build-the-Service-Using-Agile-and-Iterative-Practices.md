We should use an incremental, fast-paced style of software development to reduce the risk of failure. We want to get working software into users’ hands as early as possible to give the design and development team opportunities to adjust based on user feedback about the service. A critical capability is being able to automatically test and deploy the service so that new features can be added often and be put into production easily.

(We need to document how we addressed the things mentioned above)

**Checklist**
* Ship a functioning “minimum viable product” (MVP) that solves a core user need as soon as possible, no longer than three months from the beginning of the project, using a “beta” or “test” period if needed We built the MVP for this prototype in approximately 3 weeks.
* Run usability tests frequently to see how well the service works and identify improvements that should be made.

As the design and code matured, we conducted multiple usability tests with our users (IBM SMEs). See the following links that show us testing the app:
  * Usability Testing 1 (image)
  * Usability Testing 2 (image)

* Ensure the individuals building the service communicate closely using techniques such as launch meetings, war rooms, daily standups, and team chat tools.

We used a variety of tools and techniques to communicate closely with each other. We used status conference calls daily to keep the overall RFI response team informed. We conducted separate standup conference calls to augment the Mural tool and the Sprint tool we used for design/development/project management to minimize the impact on the delivery team. To view a screenshot of the Sprint tool usage, please go here.

* Keep delivery teams small and focused; limit organizational layers that separate these teams from the business owners.  
Our team consisted of the core members: a Delivery Lead & Scrum Master, a Product Manager, an Overall Technical Architect, Technical Architect (Interaction Designer/User Researcher/Usability Test), Front End Web Developers, Back-end Developers, Visual Designers, a DevOps Engineer, Quality Assurance Engineers, a Business Analyst, and Writer. We used collaboration tools to cross organizational layers and minimize impact. 
* Release features and improvements multiple times each month 
As the design and code matured for this prototype, we added features and design improvements daily.
* Create a prioritized list of features and bugs, also known as the “feature backlog” and “bug backlog”.
We used the Jira project management sprint tool to prioritize and manage the backlogs.
* Use a source code version control system  
We used Github as the version control system.
* Give the entire project team access to the issue tracker and version control system.
The entire team had access to the JIRA board and Github during the course of the project.
* Use code reviews to ensure quality.
We used a team coding approach so that code reviews happened as a natural activity in development. We conducted a short code review by subject matter experts prior to producing the final prototype.

# Key Questions 

1. How long did it take to ship the MVP? If it hasn’t shipped yet, when will it?  How long does it take for a production deployment? 
* The prototype MVP is done in 3 weeks time-frame. We are using automated deployment script for continuous integration and continuous deployment. The entire process of deployment takes less than 5 minutes.
2. How many days or weeks are in each iteration/sprint?  
* We implemented a 3 days sprint.
3. Which version control system is being used?  
* We used GitHub (git) for version control.
4. How are bugs tracked and tickets issued? What tool is used?  
* We have used Jira for logging and tracking bugs.
5. How is the feature backlog managed? What tool is used?  
* Feature backlog was managed by the Scrum Master and Product Owner on regular basis using Jira.
6. How often do you review and reprioritize the feature and bug backlog? 
* It was done before starting of every sprint.
7. How do you collect user feedback during development? How is that feedback used to improve the service?  
* We do follow Agile methodology for development and collect the requirements from users during backlog grooming before starting the Sprint and feedback on developed application using Sprint Demo at the time of Sprint completion. Provided feedback been prioritized for next sprint.
