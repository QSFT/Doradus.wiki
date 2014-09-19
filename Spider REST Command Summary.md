[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/REST-API-Overview (Spider)) | [Next](https://github.com/dell-oss/Doradus/wiki/Application-Management-Commands (Spider))
<br>
[Spider REST Commands](https://github.com/dell-oss/Doradus/wiki/Spider-REST-Commands): Spider REST Command Summary
<hr />
The REST API commands supported by Doradus Spider are summarized below:

| **REST Command** | **Method and URI** |
| --- | --- |
| **Application Management Commands** 
| Create Application |` POST	      /_applications` |
| Modify Application | `PUT    /_applications/{application}` |
| List All Applications |` GET    /_applications` |
| List Application | `GET    /_applications/{application}` |
| Delete Application | `DELETE    /_applications/{application}/{key}` |
| **Object Update Commands** |
| Add Batch | `POST    /{application}/{table}` |
| Update Batch | `PUT    /{application}/{table}` |
| Delete Batch | `DELETE    /{application}/{table}` |
| **Query Commands** |
| Get Object by ID | `GET    /{application}/{table}/{ID}` |
| Object Query via URI |` GET    /{application}/{table}/_query?{params}` |
| Object Query via Entity | `GET    /{application}/{table}/_query` <br> `PUT    /{application}`/{table}/_query |
| Aggregate Query via URI | `GET    /{application}/{table}/_aggregate?{params}` |
| Aggregate Query via Entity | `GET    /{application}/{table}/_aggregate` <br> `PUT    /{application}/{table}/_aggregate` |
| **Statistics Commands** |
| Refresh Table Statistics | `PUT    /{application}/{table}/_statistics/_refresh` |
| Refresh Single Statistic |` PUT    /{application}/{table}/_statistics/{stat}/_refresh` |
| Get Refresh Status | `GET    /{application}/{table}/_statistics/_status` |
| Query Statistic | `GET    /{application}/{table}/_statistics/{stat}?{params}` |
| **Task Management Commands** |
| Get All Task Status | `GET    /_tasks` |
| Get Application Task Status |` GET    /_tasks/{application`} |
| Get Table Task Status | `GET    /_tasks/{application}/{table}` |
| Get Table Task Type Status | `GET    /_tasks/{application}/{table}/{task}` |
| Modify Application Task Status | `PUT    /_tasks/{application}?{command}` |
| Modify Table Tasks Status | `PUT    /_tasks/{application}/{table}?{command}` |
| Modify Table Task Type Status | `PUT    /_tasks/{application}/{table}/{task}?{command`} |
| Start Data Cleanup Task | `POST    /_tasks/{application}/{table}/{task}/{field}[?{params}]` |
| Stop Data Cleanup Task | `DELETE    /_tasks/{application}/{table}/{task}/[{field}]` |

Details on each command are described in the following sections.