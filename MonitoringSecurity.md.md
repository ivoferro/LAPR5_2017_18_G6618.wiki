#Monitoring & Security
	
For the monitoring and security of our system we will pinpoint some aspects that will be taken in consideration, as well as some relevant measures to make our solution more robust, secure and compliant.

##Centralized Authentication Service & Management (SSO)
We will centralize our authentication using Auth0 because it is easier to monitor and makes the solution more scallable.

##System Monitoring Services
The chosen software for monitoring was Icinga2. We created a Linux server (in AWS), where it was configured with IcingaWeb2 and therefore accessible by the browser to the administrator.
The setup was not easy to implement because we had all the Back-End hosted on Azure. Azure does not allow ICMP (ping) requests, so we had to find an alternative. The solution was to monitor for HTTP / HTTPS requests. We also create access routes, Back-End for Database (... / api / status), and we directly monitor the databases. These are housed on the MLab platform, which also has quite a few restrictions. We installed external Plugins to get a minimum of information. In this way, we were able to show 4 services in each database.
As an extra feature, we made it possible to send Warning and Critical notifications to the email.

##Database Backups
We configured tasks to preform regular backups.
To save the documents from all databases, we created a Bucket S3 (in AWS). The server previously created for monitoring was also configured to encompass this functionality. We created backup scripts for each database which run every day through Linux Crontab. 
Information about each backup is also received in the email.

##Symmetric encryption
As an extra, the communications between applications uses HTTPS. Encryption is assured with this protocol. We also have activated an extension of redirection of HTTP requests to HTTPS in SPA applications. These guarantees extra security.

##Communication Monitoring & Logging
We will also persist & log the systems communications and, if possible, integrate it in the administrator’s dashboard. For the logs, we will use the Winston Node.js Logging framework and redirect the logs to a mongoDB database.

##Two Factor Authentication
We will implement an authentication that requires a second verification code sent to either email or mobile. Auth0 already offers this feature in their API.

##Suspicious Login Activity
We will implement the Auth0 suspicious activity feature, to send email alerts to users when someone logs in an unusual pattern, e.g. Logging in with a different computer, logging in different countries.

---

[Back to Overview](Overview.md)