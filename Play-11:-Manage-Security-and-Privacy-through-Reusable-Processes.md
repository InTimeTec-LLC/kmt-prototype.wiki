Our digital services have to protect sensitive information and keep systems secure. This is typically a process of continuous review and improvement which should be built into the development and maintenance of the service. At the start of designing a new service or feature, the team lead should engage the appropriate privacy, security, and legal officer(s) to discuss the type of information collected, how it should be secured, how long it is kept, and how it may be used and shared. The sustained engagement of a privacy specialist helps ensure that personal data is properly managed. In addition, a key process to building a secure service is comprehensively testing and certifying the components in each layer of the technology stack for security vulnerabilities, and then to re-use these same pre-certified components for multiple services. The following checklist provides a starting point, but teams should work closely with their privacy specialist and security engineer to meet the needs of the specific service. 

# Checklist  
* Contact the appropriate privacy or legal officer of the department or agency to determine whether a System of Records Notice (SORN), Privacy Impact Assessment, or other reviews should be conducted. 
* Determine, in consultation with a records officer, what data is collected and why, how it is used or shared, how it is stored and secured, and how long it is kept.
* Determine, in consultation with a privacy specialist, whether and how users are notified about how personal information is collected and used, including whether a privacy policy is needed and where it should appear, and how users will be notified in the event of a security breach. 
* Consider whether the user should be able to access, delete, or remove their information from the service. 
* “Pre-certify” the hosting infrastructure used for the project using FedRAMP.
* Use deployment scripts to ensure the configuration of production environment remains consistent and controllable.

# Key Questions 
1. Does the service collect personal information from the user? How is the user notified of this collection? Does it collect more information than necessary? Could the data be used in ways an average user wouldn’t expect? 
Service collects very basic information from a user (Name, email) and no personal information which can't be used in ways a user can't expect.
2. How does a user access, correct, delete, or remove personal information? 
A user can log in to the application and can navigate to "My profile" section to access or edit the information. Personal information like name and email is required for application and can't be removed, User needs to reach out to application Admin for removal of his/her account. 
3. Will any of the personal information stored in the system be shared with other services, people, or partners?
No. Only the Admin of application can access the information (name and email) of any other user. User information will not be shared with any other service or partners.
4. How and how often is the service tested for security vulnerabilities? 
Not Implemented.
5. How can someone from the public report a security issue?
Someone from the public can contact application Administrator through an email message.