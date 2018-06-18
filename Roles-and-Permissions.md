## Roles
### Super User
An administrator of the portal. The super user needs to be able to create new cases / outbreaks and define their manager.

### (Data) Manager
A manager of the case / outbreak. The manager is able to validate new users and associate their role. The manager is also the manager for all data collection questions.

### Task Force
The role "Task Force" are filled by scientists that are able to view and analyze all data.

### Responsible Authority
This role may consist of several layers. These authorities are the legal links to the "Data Collectors", e.g. a German Bundesland rules as authority for local authorities that are finally responsible for data collection. There may be several aurthorities in between the data manager and the data collector.
Responsible authorities are allowed to view and analyze only the data they are resposible for.

### Data Collector
Data collectors are realizing the data collection at local level. Data collectors are allowed to view and analyze only the data they have collected.


## Table of Roles and Permissions
| Operation | Anon | Super User | Institute Super User | Privileged User | User |
| -- | -- | -- | -- | -- | -- |
| Promote/Demote to/from Institute Super User |  | :heavy_check_mark: |  |  |  |
| Promote/Demote to/from  Privileged User |  | :heavy_check_mark: | :heavy_check_mark: |  |  |
| Add as User |  | :heavy_check_mark: |  :heavy_check_mark: |  |  |
| Validate Dataset | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Send Dataset to BfR | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| Operate on own Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| Operate on institute Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  |  
| View Results of own Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| View Results of institute Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  |  
| Edit own profile| | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| Edit Institute profile| | :heavy_check_mark: | :heavy_check_mark: |  |  |  


### Fields for users:

name; email (=login); phone number; institution; access rights; password
