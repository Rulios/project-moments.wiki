### Description

The power of this app relies on the habit that the user has to input Moments to the app. So reminding the user every often is a huge win-win for the user, because it'll contribute to the final result (the movie). 

The notification can be configurable by Project. Meaning, each project can have it's own notification settings. 

Notification options: 

- Every day: for each day, the app will notify the user to upload a Moment to the Project. 
- Every week: for every 7 days. 
- Every month
- Every year
- Every specific day of the month: works like every month, except the user will be notified every certain day number of the month. For example, every 17th day of the month. The app will notify the user when on january 17th, february 17th, ..., and so on. 
- Every X day (x is a variable value)
- Random: notifies the user randomly between 2 - 30 days. When this setting is on, a random calculation must be made everytime a notification goes on. 
- Predictive (optional): okay, this is a little hard to understand because this will use AI to predict when will be the next time the user would like to upload a Moment to the Project. This prediction will be based on the dates and time frames that the Moments of a Project has. 


## System behaviour

### Before 

The system must compute the notification depending on what the user chose at the notification settings of the Project. 

### During 

The system pop-up a notification to the User. 
The notification are meant to be saved. 

### After

In both cases, the system should store the notification. 

**If the user clicks the notification**

The system should redirect the user to the intended view based on the text of the notification 

**If the user ignores the notification**

The system should store the notification, so the user can do what the notification is asking at a later date. 


