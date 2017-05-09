| Code  | Description                                  | Type of attribute | Module |
|-------|----------------------------------------------|-------------------|--------|
| AT001 | The system must be able to process data 24x7 |    Availability   | Participants, Participation System      |
| AT002 | Easily modify some parts of the application: Change the parser of input data|  Modifiability|CitizensLoader|
| AT003 |Eaasily modify some parts of the application: Add an error reporting feature|   Modifiability|CitizensLoader    |
| AT004 | Easily modify some parts of the application: Add other output files to generate the letters |Modifiability|CitizensLoader|
| AT005 |Easily modify some parts of the application: Enable password change by users|Modifiability|Participants|
| AT006|Easily modify some parts of the application: Enable different formats to be used by the web service|Modifiability|Participants|
| AT007|The performance of the data loading system is reasonable (not too slow, but not critical)|Performance | CitizensLoader|
| AT008|The system should warrant the confidentiality of the citizens data|Securrity|All|
| AT009|It must be testable that the web service behaves as expected|Testability| Participants |
| AT010|It must be testable that the user loading process is correct|Testability| CitizensLoader | 
| AT011|The data loading system must be easy to use by system administrator users which are familiar with Unix-like tools.|Usability| CitizensLoader |
| AT012|The querying web service must be used by automated processes that can query the status of the system.|Interoperability | Participants|
| AT013|The system must be simple and easy to develop| Simplicity | All |
| AT014|The system should be easily deployable| Deployability | All|
| AT015|Easily modify some parts of the application: Restrict who and in what manner will see the dashboard| Modifiability | Dashboard |
| AT016|The dashboard reflects the changes in the participation system as they are produced | Performance| Dashboard, Participation System|
| AT017|The system should warrant the confidentiality of the votes| Securrity | Dashboard, Participation System|
| AT018|The system should warrant that the dashboard can only be viewed by the people authorized| Securrity| Dashboard|
| AT019|The system should warrant that a proposal only allows one vote per participant| Securrity| Participation System|
| AT020|It must be testable that the Kafka Stream shows the statistics properly. It will be tested independently with a small simulator that generate random events| Testability| Dashboard |
| AT021|The statistics of the participation system will be displayed in an intuitive way| Usability | Dashboard|
| AT022|The different parameters of the Participation System should be easy to configure| Usability | Participation System|
| AT023|The dashboard must update the information dynamically and in real time without user interaction.| Interoperability | Dashboard |
| AT024|The system will be able to show and process data in a low response time even if the number of users connected at the same time reach 2500.| Scalability | Dashboard, Participation System|