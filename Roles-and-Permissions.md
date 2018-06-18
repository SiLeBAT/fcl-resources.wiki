## Roles
The FCL-System supports the following roles:
1. Administrator
2. (Data) manager
3. Task Force
4. Responsible authority
5. Data collector

The administrator is able to create new cases / outbreaks. Within an outbreak further roles are associated with further users. On top there is the manager of the case. The manager is able to validate new users and assiciate their role. The manager is also the manager for all data collection issues. The role "Task Force" are the scientists that are able to view and analyze all data. "Responsible authority" may consist of several layers. These authorities are the legal links to the "data collectors", e.g. a German Bundesland rules as authority for local authorities that are finally responsible for data collection. There may be several aurthorities in between the data manager and the data collector. All data collectors and responsible authorities are allowed to view and analyze only the data they are resposible for.


## The MiBi Roles
### Super User
An administrator of the MiBi Site. The super user needs to be able to define the institute super user for each institution and to edit institutional and user data.

### Anonymous
An anonymous visitor of the MiBi site who uses the available services without identifying herself to the system through the MiBi login.

### Institute Super User
An institute administrator responsible for user management at a given institution.

### Privileged User
A user who can see and operate on his own data and the data of the institute the user is assigned to. 

### User
A user who can see and operate on his own data.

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

### Fields for institution:

postal address; institutional phone number;
