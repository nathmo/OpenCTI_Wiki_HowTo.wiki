OpenCTI is a platform to gather and work with intelligence data
https://opencti-platform.github.io/docs/getting-started/introduction
## 1) What is OpenCTI
Opencti is a tool that can be used to store and link knowledge in the CTI field.
in layman's terms, its a virtual board like the following one where you can link information about cyber related stuff
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/898cac5034e864b37ab74c2d2eebedd2.jpg?raw=true)
## 2) Vocabulary
Here is the Definition for a few terms and abbreviation :
(add the one you didnt knew and dont hesitate to complete this page)
## 3) How to connect to the Platform
to connect to the platfom you need to use a modern web browser (google chrome work well)
## 4) How to interact with the platform
once youre logged into the platform you shoudl see something like this
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/1.PNG?raw=true)
In red : The main navigation bar you can expand it using the arrow located in the bottom of the bar.
This navigation bar allow you to select different menu (from top to bottom):
* Dashboard -> this is what you see on this picture. its a summary of the ammount of data in the system
* Threats -> here you can see all The APT, the malware and other threats related date
* Techniques -> allow you to browse the knlowledge on TTP
* Signatures -> same as before but for technical artifacts like IOCS
* Reports -> this is the place where you can see the report that are imported and extract a structured knowledge out of it (see the section about this)
* Entities -> this allow you to see the actor of the cyber world (country, company, etc)
* Explore -> this is still under development but once ready it will allow you to create new relation between the knowledge.
In green is the contextual submenu bar : This bar contains different menu for each page of the platform. For instance its there that you will be able to list all the APT or malware if youre in threats the Threats
In gray is the search bar : Allow you to search for word in document and entities EX everything related to APT1
In blue is the import button : Allow you to upload pdf or stix file on the platform
In yellow is the account settings : allow you to logout or set information and settings that are personal
#### 4.1) How to manually add knownledge
lets say you want to add a new  malware to OpenCTI.
to do so : click on the related menu of the main navigation bar (Threats for this example)
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/2.PNG?raw=true)
Then click on the related submenu on the contextual submenu bar (Malware)
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/3.PNG?raw=true)
you may have noticed a red + button on the bottom right corner of the page. If you click on it a menu on the right appear
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/4.PNG?raw=true)
in this menu named "Create a malware" you can set the new of your new malware, a description about what it is the phase of the killchain at which it operate and the author of the malware (an entitity not a threats actor (its okay if you dont know who made the malware, just stick to the fact)) when youre done click on create.
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/5.PNG?raw=true)
Now the malware you added should be on the list. you can click on it (Nottice that the contextual submenu bar changed again)
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/6.PNG?raw=true)
you land on the overview where you see the report that mentionned the entitys, some note that you may wanna add, and general information.
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/7.PNG?raw=true)
In Orange : The plus button is now an edit button if you need to correct data entered previously
in green : The contextual menu bar
* Overview -> (explanned two line before)
* Knowledge ->  allow you to add relation about the malware (in which Incident it appeared, which APT, you get the idea)
* reports -> show you the reports where the Malware appeared and allow you to search in them
* Indicators -> same as in knowledge you can add technical evidence with the Orange + (like IOC, etc)
* allow you to upload file related to the malware (dump of memory, screenshot, exe, word document about it)
* History -> Show you the lasted modification on the file
Knowledge sub menu :
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/8.PNG?raw=true)
This menu let you choose the categorie to which the knowledge belong and the one that exist
if you click on red plus there you can add new knowledge. you have a list with the recent entities and if the one youre looking for is not in it you can search it using the search bar on top
 once you clicked on the entity youre interested in, you can set the relationship (that match the direction of the arrow)
the confidence level (how certain are you about the information) and some other details that depend of the context
The methodology behind this example is the same if you want to add an APT, an organisation or other data to OpenCTI and can be broken down in two step :
1) create the entity -> the plus when you are in the entity view
2) link it to related entity -> The Plus button on the knowledge tab of a specific entity
#### 4.2) How to import a report and extract the knowledge from it
OpenCTI is able to detect keyword of APT, malware, IOC, organisation, and other related word in report then you can add the relationship between them to  extract knowledge
## 5) How does OpenCTI work
![](https://github.com/nathmo/OpenCTI_Wiki_HowTo/blob/master/architecture.png)
Shiny isnt it ?
here is a quick explanation about the buzzword on the schema :
* React : It's  a javascript framwork to make web interface (the website looks good because of it)
* GraphQL : A way of requesting data "Give me every Malware that contains the Letters "FU" and where discovered in 2017"
* Grakn : a database, (think an excel sheet where the data are stored except its not an excel sheet)
* Elasticsearch : You have data great. but you want to know where they are exactly. elastic keep a phonebook of the data to retrieve them easily. its called an index
* Redis : this is a database in the same sense as grakn but it only keep temporary data (kind of like RAM)
* RabbitMQ : this is like an internal mail system such that stuff from outside can come in (shiny report from MITRE)
* Python : This is a programmation language. connectors are plugins made by other people to add functionallity (like fetching the MITRE report automatically)
OpenCT