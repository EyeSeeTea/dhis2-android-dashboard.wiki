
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



At this point starts the pull of all the chart, map, eventchart... images:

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

# When adds a interpetration comment:

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/interpretations/?paging=false&fields=id

Post https://play.dhis2.org/android-previous1/api/interpretations/BR11Oy1Q4yR/comments

Body:
```
{
   "interpretations":[
      {
         "created":"2017-10-12T13:40:53.940",
         "lastUpdated":"2017-10-12T13:40:53.940",
         "name":"jGZx0tKq3VD",
         "id":"jGZx0tKq3VD",
         "displayName":"jGZx0tKq3VD",
         "type":"REPORT_TABLE",
         "text":"Kenema is performing poorly.",
         "access":{
            "read":true,
            "update":true,
            "externalize":false,
            "delete":true,
            "write":true,
            "manage":true
         },
         "reportTable":{
            "lastUpdated":"2016-10-12T13:39:28.836",
            "created":"2016-10-12T13:39:28.836",
            "name":"ANC: ANC visits 1-3 last 12 months",
            "id":"zuWbqiD6zWM",
            "displayName":"ANC: ANC visits 1-3 last 12 months"
         },
         "user":{
            "lastUpdated":"2017-01-26T19:36:36.100",
            "created":"2012-11-21T12:02:04.303",
            "name":"Tom Wakiki",
            "id":"GOLswS44mh8",
            "displayName":"Tom Wakiki"
         },
         "comments":[

         ]
      },
      {
         "created":"2017-10-12T13:40:29.923",
         "lastUpdated":"2017-10-12T13:40:29.923",
         "name":"CUrKnl83HWP",
         "id":"CUrKnl83HWP",
         "displayName":"CUrKnl83HWP",
         "type":"REPORT_TABLE",
         "text":"We can see that Port Loko is performing well.",
         "access":{
            "read":true,
            "update":true,
            "externalize":false,
            "delete":true,
            "write":true,
            "manage":true
         },
         "reportTable":{
            "lastUpdated":"2016-10-12T13:39:28.836",
            "created":"2016-10-12T13:39:28.836",
            "name":"ANC: ANC visits 1-3 last 12 months",
            "id":"zuWbqiD6zWM",
            "displayName":"ANC: ANC visits 1-3 last 12 months"
         },
         "user":{
            "lastUpdated":"2017-01-26T19:36:36.100",
            "created":"2012-11-21T12:02:04.303",
            "name":"Tom Wakiki",
            "id":"GOLswS44mh8",
            "displayName":"Tom Wakiki"
         },
         "comments":[

         ]
      },
      {
         "created":"2017-10-12T13:40:03.309",
         "lastUpdated":"2017-10-12T13:40:03.309",
         "name":"J0LI9p1FlIc",
         "id":"J0LI9p1FlIc",
         "displayName":"J0LI9p1FlIc",
         "type":"REPORT_TABLE",
         "text":"This table lets us compare ANC visits across all districts for the last 12 months. ",
         "access":{
            "read":true,
            "update":true,
            "externalize":false,
            "delete":true,
            "write":true,
            "manage":true
         },
         "reportTable":{
            "lastUpdated":"2016-10-12T13:39:28.836",
            "created":"2016-10-12T13:39:28.836",
            "name":"ANC: ANC visits 1-3 last 12 months",
            "id":"zuWbqiD6zWM",
            "displayName":"ANC: ANC visits 1-3 last 12 months"
         },
         "user":{
            "lastUpdated":"2017-01-26T19:36:36.100",
            "created":"2012-11-21T12:02:04.303",
            "name":"Tom Wakiki",
            "id":"GOLswS44mh8",
            "displayName":"Tom Wakiki"
         },
         "comments":[

         ]
      },
      {
         "created":"2017-10-12T13:37:36.635",
         "lastUpdated":"2017-10-12T13:37:36.635",
         "name":"rVHVHNwCR9e",
         "id":"rVHVHNwCR9e",
         "displayName":"rVHVHNwCR9e",
         "type":"CHART",
         "text":"This chart compares the last 12 months of ANC visits.",
         "access":{
            "read":true,
            "update":true,
            "externalize":false,
            "delete":true,
            "write":true,
            "manage":true
         },
         "chart":{
            "lastUpdated":"2016-10-12T13:43:51.865",
            "created":"2016-10-12T13:43:51.865",
            "name":"ANC: ANC visits 1-3",
            "id":"TXEuSlSmajM",
            "displayName":"ANC: ANC visits 1-3"
         },
         "user":{
            "lastUpdated":"2017-01-26T19:36:36.100",
            "created":"2012-11-21T12:02:04.303",
            "name":"Tom Wakiki",
            "id":"GOLswS44mh8",
            "displayName":"Tom Wakiki"
         },
         "comments":[

         ]
      },
      {
         "created":"2017-10-10T18:25:18.041",
         "lastUpdated":"2017-10-10T18:25:18.041",
         "name":"dxonW4Vapxq",
         "id":"dxonW4Vapxq",
         "displayName":"dxonW4Vapxq",
         "type":"REPORT_TABLE",
         "text":"This table provides a useful overview of immunization doses given over time.",
         "access":{
            "read":true,
            "update":true,
            "externalize":false,
            "delete":true,
            "write":true,
            "manage":true
         },
         "reportTable":{
            "lastUpdated":"2015-07-15T15:25:19.578",
            "created":"2014-11-03T10:45:12.670",
            "name":"Immunization: Data by districts last 4 quarters",
            "id":"IDgeKC48UXd",
            "displayName":"Immunization: Data by districts last 4 quarters"
         },
         "user":{
            "lastUpdated":"2017-01-26T19:36:36.100",
            "created":"2012-11-21T12:02:04.303",
            "name":"Tom Wakiki",
            "id":"GOLswS44mh8",
            "displayName":"Tom Wakiki"
         },
         "comments":[

         ]
      },
      {
         "created":"2017-10-10T18:20:04.272",
         "lastUpdated":"2017-10-10T18:20:04.272",
         "name":"Db1s6CsNsca",
         "id":"Db1s6CsNsca",
         "displayName":"Db1s6CsNsca",
         "type":"CHART",
         "text":"Bo, Tonkolili and Western Area are the best performers.",
         "access":{
            "read":true,
            "update":true,
            "externalize":false,
            "delete":true,
            "write":true,
            "manage":true
         },
         "organisationUnit":{
            "lastUpdated":"2015-04-24T11:21:00.090",
            "created":"2012-11-13T12:20:53.028",
            "name":"Sierra Leone",
            "id":"ImspTQPwCqd",
            "displayName":"Sierra Leone"
         },
         "chart":{
            "lastUpdated":"2016-10-11T18:13:17.551",
            "created":"2016-10-11T18:13:17.551",
            "name":"ANC: 1 and 3 coverage Yearly",
            "id":"UlfTKWZWV4u",
            "displayName":"ANC: 1 and 3 coverage Yearly"
         },
         "user":{
            "lastUpdated":"2017-01-26T19:36:36.100",
            "created":"2012-11-21T12:02:04.303",
            "name":"Tom Wakiki",
            "id":"GOLswS44mh8",
            "displayName":"Tom Wakiki"
         },
         "comments":[

         ]
      }
   ]
}
```


https://play.dhis2.org/android-previous1/api/interpretations/BR11Oy1Q4yR?fields=created,lastUpdated,comments[id,created,lastUpdated]
