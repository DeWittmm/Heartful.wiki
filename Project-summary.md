**Team Members**: Michael DeWitt, Spencer Lewson, Joel Shaffer

**Project Owner**: Spencer Lewson

**Scrum Master**: Joel Shaffer

# Vision and Scope: 
Heartful intends to redefine how people look at Medical Data. Empowering the user to easily and quickly look through open sourced medical data and draw simple statistical conclusions (Mean, Variance, etc.). This project is used in conjunction with a Cal Poly built Pulse Oximeter to offer the user of this product a full stack of information. 

# Low-Fidelity Prototype: 


![](http://i.imgur.com/EslPbEX.png)

Users will gather blood oximetry data using with their personal blood oximeter.  The blood oximeter will interface with an iPhone, which will relay the information back to the server for storage and aggregation.  Users will be able to query the server for data, analysis, and more.

![](http://i.imgur.com/DOo2KfP.png)

The Heartful webpage will display your blood oximetry data and provide some analysis on your health.  It will also show comparisons to other users and averages from health databases.

***

# REST API: 
Heartful will leverage existing medical data to give the user an idea of where they stand in relation to others. The API will provide the following capabilities: 

POST/PUT - Login User. Logout User. (Leveraging Django's User for security)
  
GET - Statistical Analysis of existing medical data.
/analysis/{dataset}/avg

POST - Allows the user to semi-anonymously add their health information to the database.   


# Agile Project Tracking Tool: 
Taiga.io -- log in credentials have been provided to project's current stakeholders.


# Data Sources: 

[opensource.com](http://opensource.com/health)

[data.gov](https://data.cms.gov/Medicare/Inpatient-Prospective-Payment-System-IPPS-Provider/97k6-zzx3)

[Clinical Data](http://www.masimo.com/cpub/clinical-evidence.htm)