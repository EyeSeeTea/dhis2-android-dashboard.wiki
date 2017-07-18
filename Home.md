
# API benchmark
Here we will describe the API calls the app is doing against the server


# Login:

https://play.dhis2.org/android-previous1/api/me/?fields=id,created,lastUpdated,name,displayName,firstName,surname,gender,birthday,introduction,education,employer,interests,jobTitle,languages,email,phoneNumber,organisationUnits[id]

https://play.dhis2.org/android-previous1/api/system/info/


# First pull (starts after the login):

Dashboards:

https://play.dhis2.org/android-previous1/api/dashboards?paging=false&fields=id


https://play.dhis2.org/android-previous1/api/dashboards?paging=false&fields=id,created,lastUpdated,name,displayName,access,dashboardItems[id,created,lastUpdated,name,displayName,access,type,shape,messages,chart[id,created,lastUpdated,name,displayName,access],eventChart[id,created,lastUpdated,name,displayName,access]map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],eventReport[id,created,lastUpdated,name,displayName,access],users[id,created,lastUpdated,name,displayName,access],reports[id,created,lastUpdated,name,displayName,access],resources[id,created,lastUpdated,name,displayName,access]]


https://play.dhis2.org/android-previous1/api/dashboardItems?paging=false&fields=id,created,lastUpdated,shape


Charts: 

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id


https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id,created,lastUpdated,name,displayName

EventCharts:

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id,created,lastUpdated,name,displayName

Maps:

https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id,created,lastUpdated,name,displayName

ReportTables:

https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id,created,lastUpdated,name,displayName

EventReports:


https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id,created,lastUpdated,name,displayName

Users:

https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id,created,lastUpdated,name,displayName

Reports:

https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id,created,lastUpdated,name,displayName

Documents (this block is executed two times):

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName

Second time:

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName


Starts async calls to download all the dashboard images one by one in other thread
Only one call by dashboard item.
Example of chart:

https://play.dhis2.org/android-previous1/api/charts/CNkMibmx1Zr/data.png?width=480&height=320

Example of Map:

https://play.dhis2.org/android-previous1/api/maps/Juj0mETi7L2/data.png?width=480&height=320

Example of EventChart:

https://play.dhis2.org/android-previous1/api/eventCharts/lUhwbwHKnSe/data.png?width=480&height=320


Interpretations: 


https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id,created,lastUpdated,name,displayName,access,text,type,chart[id,created,lastUpdated,name,displayName,access],map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],user[id,created,lastUpdated,name,displayName,access],dataSet[id,created,lastUpdated,name,displayName,access],period[id,created,lastUpdated,name,displayName,access],organisationUnit[id,created,lastUpdated,name,displayName,access],comments[id,created,lastUpdated,name,displayName,access,user[id,created,lastUpdated,name,displayName,access],text]

End of login and pull.

## Actions

# Click on single reportTable:

https://play.dhis2.org/android-previous1/api/reportTables/xIWpSo5jjT1/data.html

# Add interpretation comment:

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id


Method: Post
Url: https://play.dhis2.org/android-previous1/api/interpretations/BR11Oy1Q4yR/comments
Body:
```
The user comment.
```


https://play.dhis2.org/android-previous1/api/interpretations/BR11Oy1Q4yR?fields=created,lastUpdated,comments[id,created,lastUpdated]


#  Edit interpretation comment:

 https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id,created,lastUpdated,name,displayName,access,text,type,chart[id,created,lastUpdated,name,displayName,access],map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],user[id,created,lastUpdated,name,displayName,access],dataSet[id,created,lastUpdated,name,displayName,access],period[id,created,lastUpdated,name,displayName,access],organisationUnit[id,created,lastUpdated,name,displayName,access],comments[id,created,lastUpdated,name,displayName,access,user[id,created,lastUpdated,name,displayName,access],text]&filter=lastUpdated:gt:2017-07-18T21:35:32.373Z

Method: Put

Url: https://play.dhis2.org/android-previous1/api/interpretations/jGZx0tKq3VD/comments/lqhxGfbsntb

Body:

```new comment ```

 https://play.dhis2.org/android-previous1/api/interpretations/jGZx0tKq3VD?fields=[created,lastUpdated]

# Delete interpretation comment

 https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id,created,lastUpdated,name,displayName,access,text,type,chart[id,created,lastUpdated,name,displayName,access],map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],user[id,created,lastUpdated,name,displayName,access],dataSet[id,created,lastUpdated,name,displayName,access],period[id,created,lastUpdated,name,displayName,access],organisationUnit[id,created,lastUpdated,name,displayName,access],comments[id,created,lastUpdated,name,displayName,access,user[id,created,lastUpdated,name,displayName,access],text]&filter=lastUpdated:gt:2017-07-18T21:36:05.952Z


Method DELETE
Url: https://play.dhis2.org/android-previous1/api/interpretations/jGZx0tKq3VD/comments/lqhxGfbsntb


 https://play.dhis2.org/android-previous1/api/interpretations/jGZx0tKq3VD?fields=[created,lastUpdated]


#  Edit Images size in settings:
The images are reloaded when they are shown in the list

Example:

https://play.dhis2.org/android-previous1/api/charts/AVZpYsdG44G/data.png?width=500&height=500



# Sync button:

https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z

 https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z 

https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z

 https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z

https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z
 

https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:24:50.446Z

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:32.580Z

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:32.580Z

Starts async calls to download all the dashboard images one by one in other thread:

Example of chart:

https://play.dhis2.org/android-previous1/api/charts/CNkMibmx1Zr/data.png?width=480&height=320

Example of Map:

https://play.dhis2.org/android-previous1/api/maps/Juj0mETi7L2/data.png?width=480&height=320

Example of EventChart:

https://play.dhis2.org/android-previous1/api/eventCharts/lUhwbwHKnSe/data.png?width=480&height=320

Starts interpretation pull:

https://play.dhis2.org/android-previous1/api/system/info/ 

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id,created,lastUpdated,name,displayName,access,text,type,chart[id,created,lastUpdated,name,displayName,access],map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],user[id,created,lastUpdated,name,displayName,access],dataSet[id,created,lastUpdated,name,displayName,access],period[id,created,lastUpdated,name,displayName,access],organisationUnit[id,created,lastUpdated,name,displayName,access],comments[id,created,lastUpdated,name,displayName,access,user[id,created,lastUpdated,name,displayName,access],text]&filter=lastUpdated:gt:2017-07-18T21:41:50.918Z


Download all the interpretation items again:
https://play.dhis2.org/android-previous1/api/charts/UlfTKWZWV4u/data.png?width=500&height=500



# Delete dashboard:

 https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/dashboards?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/dashboards?paging=false&fields=id,created,lastUpdated,name,displayName,access,dashboardItems[id,created,lastUpdated,name,displayName,access,type,shape,messages,chart[id,created,lastUpdated,name,displayName,access],eventChart[id,created,lastUpdated,name,displayName,access]map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],eventReport[id,created,lastUpdated,name,displayName,access],users[id,created,lastUpdated,name,displayName,access],reports[id,created,lastUpdated,name,displayName,access],resources[id,created,lastUpdated,name,displayName,access]]&filter=lastUpdated:gt:2017-07-18T21:52:36.965

 https://play.dhis2.org/android-previous1/api/dashboardItems?paging=false&fields=id,created,lastUpdated,shape&filter=lastUpdated:gt:2017-07-18T21:52:36.965

Method: Delete
URL: https://play.dhis2.org/android-previous1/api/dashboards/nghVC4wtyzi

Starts async calls to download all images one by one in other thread:
Example query by image: https://play.dhis2.org/android-previous1/api/maps/voX07ulo2Bq/data.png?width=500&height=500

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

 https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id%2Ccreated%2ClastUpdated%2Cname%2CdisplayName&filter=lastUpdated%3Agt%3A2017-07-18T21%3A52%3A39.300Z

 https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

 https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

 https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

 https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T21:52:39.300Z


https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id

 https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id,created,lastUpdated,name,displayName,access,text,type,chart[id,created,lastUpdated,name,displayName,access],map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],user[id,created,lastUpdated,name,displayName,access],dataSet[id,created,lastUpdated,name,displayName,access],period[id,created,lastUpdated,name,displayName,access],organisationUnit[id,created,lastUpdated,name,displayName,access],comments[id,created,lastUpdated,name,displayName,access,user[id,created,lastUpdated,name,displayName,access],text]&filter=lastUpdated:gt:2017-07-18T21:52:44.034Z

Starts async calls to download all the interpretation item images one by one:
Example: https://play.dhis2.org/android-previous1/api/charts/UlfTKWZWV4u/data.png?width=500&height=500


# Add new dashboard

 https://play.dhis2.org/android-previous1/api/system/info/

Starts async calls to download all the dashboard images one by one
[Examples](https://github.com/EyeSeeTea/dhis2-android-dashboard/wiki/Home/#Examples)

https://play.dhis2.org/android-previous1/api/dashboards?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/dashboards?paging=false&fields=id,created,lastUpdated,name,displayName,access,dashboardItems[id,created,lastUpdated,name,displayName,access,type,shape,messages,chart[id,created,lastUpdated,name,displayName,access],eventChart[id,created,lastUpdated,name,displayName,access]map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],eventReport[id,created,lastUpdated,name,displayName,access],users[id,created,lastUpdated,name,displayName,access],reports[id,created,lastUpdated,name,displayName,access],resources[id,created,lastUpdated,name,displayName,access]]&filter=lastUpdated:gt:2017-07-18T22:24:23.021

https://play.dhis2.org/android-previous1/api/dashboardItems?paging=false&fields=id,created,lastUpdated,shape&filter=lastUpdated:gt:2017-07-18T22:24:23.021

Method Post
Url:  https://play.dhis2.org/android-previous1/api/dashboards/
Body: 
```
{
   "access":{
      "delete":true,
      "externalize":true,
      "manage":true,
      "read":true,
      "update":true,
      "write":true
   },
   "created":"2017-07-18T22:24:23",
   "displayName":"ina dashboard",
   "lastUpdated":"2017-07-18T22:24:23",
   "name":"ina dashboard",
   "id":null,
   "dashboardItems":null
}
```

Starts async calls to download all the dashboard images one by one in other thread, examples.

https://play.dhis2.org/android-previous1/api/dashboards/rQpUcIduvRK?fields=created,lastUpdated

https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/charts?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

 https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/eventCharts?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

 https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/maps?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/reportTables?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/eventReports?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

 https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/users?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

 https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/reports?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

 https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id

https://play.dhis2.org/android-previous1/api/documents?paging=false&fields=id,created,lastUpdated,name,displayName&filter=lastUpdated:gt:2017-07-18T22:24:25.287Z

 https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id 

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id,created,lastUpdated,name,displayName,access,text,type,chart[id,created,lastUpdated,name,displayName,access],map[id,created,lastUpdated,name,displayName,access],reportTable[id,created,lastUpdated,name,displayName,access],user[id,created,lastUpdated,name,displayName,access],dataSet[id,created,lastUpdated,name,displayName,access],period[id,created,lastUpdated,name,displayName,access],organisationUnit[id,created,lastUpdated,name,displayName,access],comments[id,created,lastUpdated,name,displayName,access,user[id,created,lastUpdated,name,displayName,access],text]&filter=lastUpdated:gt:2017-07-18T22:24:29.908Z


# Examples:

Example of chart:

https://play.dhis2.org/android-previous1/api/charts/CNkMibmx1Zr/data.png?width=480&height=320

Example of Map:

https://play.dhis2.org/android-previous1/api/maps/Juj0mETi7L2/data.png?width=480&height=320

Example of EventChart:

https://play.dhis2.org/android-previous1/api/eventCharts/lUhwbwHKnSe/data.png?width=480&height=320
