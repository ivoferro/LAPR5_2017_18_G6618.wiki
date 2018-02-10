# Monitoring

## System Monitoring Services

The software chosen for monitoring was Icinga2.
In this way, we created a Linux server (in AWS), where it was configured with IcingaWeb2 and therefore accessible by the browser to the administrator.

The setup was not easy to implement because we had all Back-End hosted on Azure.
Azure does not allow ICMP (ping) requests, so we had to find an alternative.
The solution was to monitor for HTTP / HTTPS requests.
We also create access routes, Back-End for Database (... / api / status), and we directly monitor the databases.
These are housed on the MLab platform, which also has quite a few restrictions.
We install external Plugins to get a minimum of information.
In this way, we were able to show 4 services in each database.

As an extra feature, we set up sending Warning and Critical notifications to the email.

## Database Backups

We configure tasks to preform regular backups.

To save the documents from all databases, we created a Bucket S3 (in AWS).
The server previously created for monitoring was also configured to encompass this functionality.
We create backup scripts for each database and through Linux Crontab, they run every day.

Information about each backup is also received in the email.

## Symmetric encryption

As an extra, the communications between applications are made by HTTPS.
As we know, with this protocol, encryption is assured.
To complete, we have activated an extension of redirection of HTTP requests to HTTPS in applications browsable by the browser (SPA), to guarantee 100% this security measure.