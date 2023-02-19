### Description

Projects are the organizational block of this app. A user can create various Projects. Each project can have many Moments. 

The fields that describes a Project are: 

* Name 
* Moments[1 to many]
* Notification period (How often to remind the user to append a Moment to this project)
* Date of creation


## System behaviour and flow

### Before 

when the User navigates to the respective view or component that contains this feature, the system must provide all input or output media to let the user perform the action to consume the feature. 



### During 


* **When the User creates a Project**

The system must validate all the respective fields, and add a row in the Project Schema. 

* **When the user updates a Project**

The system must change all the respective fields except "Date of Creation" of the referred row(Project) in the Project Schema. 

* **When the user deletes a Project**

The system must delete the referred row in the Project Schema. 
The system **MUST NOT** delete any Moment that is associated to the referred Project. 


### After

The system must show feedback that the user has consumed the feature. 



