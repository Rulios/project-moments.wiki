### Description

Moments are the foundational elements in the app, it contains what the user wants to store as a memory. A Moment can consist of a Photo or a Video. 

If a Moment is a video, it should be less than 10 seconds (can be further reviewed, but initially, 10 sec can be ok)

Singular = Moment
Plural = Moments

The fields that describes a Moment are: 

* Description
* File Location (system purpose)
* Date of creation


## System behaviour and flow

### Before 


* **When the user wants to create a Moment** 

The system must open the device camera and let the user to capture the moment. The camera must let the user record a video or take a photo.


* **When the user wants to UPLOAD (create) a Moment**

The system must open the device's File Explorer and let the user select various or one file. 


* **When the user wants to update a Moment**

The system must show the editable fields of a Moment: 


* Description

* **When the user wnats to delete a Moment**

The system must show an available actionable component referring to the Moment to be deleted. 


### During 


* **When the user wants to create a Moment** 

Once taken the moment, the system must show an OPTIONAL input field for the "Description" field to the user so it can be filled. 

The system must show a field that the user can use to select the Project that the Moment(s) can be associated. 

The system must allow the user to preview the captured Moment. 


* **When the user wants to UPLOAD (create) a Moment**

The system must show a Carousel of the selected Moments, and enable an input field for each Moment to be described. 

The system must show a field that the user can use to select the Project that the Moment(s) can be associated. 

The system must allow the user to preview  the captured Moment. 


* **When the user wants to delete a Moment**

The system must warn the user about the irreversive action. 


### After

The system must show feedback that the user has consumed the feature. 



