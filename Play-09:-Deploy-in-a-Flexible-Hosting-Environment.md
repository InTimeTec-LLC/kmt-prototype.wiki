Our services should be deployed on flexible infrastructure, where resources can be provisioned in real-time to meet spikes in traffic and user demand. Our digital services are crippled when we host them in data centers that market themselves as “cloud hosting” but require us to manage and maintain hardware directly. This outdated practice wastes time, weakens our disaster recovery plans, and results in significantly higher costs. 

# Checklist 

* Resources are provisioned on demand  
* Resources scale based on real-time user demand  
* Resources are provisioned through an API  
* Resources are available in multiple regions  
* We only pay for resources we use  
* Static assets are served through a content delivery network  
* Application is hosted on commodity hardware 

# Key Questions
 
1. Where is your service hosted?
* Service is hosted in AWS instance and publicly accessible.

2. What hardware does your service use to run?
* Service can run on hardware having Core i5 processor with 8GB RAM.   

3. How much capacity is available in your hosting environment?
* As Amazon EC2 instance is being used to host the application, the capacity of instance gets increased based on demand.

4. How long does it take you to provision a new resource, like an application server?  
* We have automated scripts to setup and host application server, it will not take more than an hour to provision a new resource and do the deployment on the same. 

5. How are you paying for your hosting infrastructure (e.g., by the minute, hourly, daily, monthly, fixed)? 
* Hourly

6. Is your service hosted in multiple regions, availability zones, or data centers? 
* No. Hosting in multiple regions and availability zones within AWS will not be taking much time due to the current implementation of CI/CD.

7. What would be the impact of a prolonged downtime window?
* User will not be able to access the application as the application hosting environment has not been configured with in multiple regions or data centers, the application will be down until the manual intervention to recover the instance.
  
8. How often do you need to contact a person from your hosting provider to get resources or to fix an issue?
* Never till now.
