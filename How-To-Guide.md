Appointment Booking System
====== 


## Installation and running
  Follow these steps in order to run the program:
  - Clone the `develop` branch locally (not needed if code was downloaded in submission zip)
  - Navigate to the root of the directory (`repository` folder in the submission zip)
  - Using the current folder on the command line, run the command `./gradlew run` on Mac/Linux or `gradlew.bat run` on windows
 - Or, to run from the .jar build and run the command `java -jar SEPT-2017.jar`


## Building
 - To create a new .jar build from scratch, run the command `./gradlew jar` on Mac/Linux or `gradlew.bat jar` on windows
 - The .jar file will be saved in the `build\libs` directory



## Login
[[https://github.com/jonbutler8/septimages/blob/master/v1/login.png]]
  From this screen, you can log in by filling out the form with these existing test users and clicking `login`:
   - username: `businessowner` password: `password` __(Business owner account)__
   - username: `customer` password: `password` __(Customer account)__
   - username: `superuser` password: `password` __(Super user account)__

Or, you can create a new customer account by clicking `register`. 

#### Customer registration form
[[https://github.com/jonbutler8/septimages/blob/master/v2/register2.png]]
 
In order to register a customer account, all fields in the form must be filled out. Tips will appear to instruct you on the correct format for each field as you type. A drop-down menu will allow you to select which business the customer account is being created for. Click `Register` when the form is complete, or click `Login` to return to the login screen. For details on how to create a business owner account, see the Super User Functionality section. 


 ## Global navigation
[[https://github.com/jonbutler8/septimages/blob/master/v1/globalNav.png]]
 Once you are logged in as a user, the functionality on the top right of the interface screen will be unlocked. From here, you can return to the login screen with `Log out`, or return to the home screen for your user type with `Back to home`. Your username is also displayed here.


Business Owner Functionality
------
[[https://github.com/jonbutler8/septimages/blob/master/v2/BOHome.png]]

If you log in as a business owner, you are presented with this menu. Click the desired option to proceed to its screen.

 ### Modify services
[[https://github.com/jonbutler8/septimages/blob/master/v2/modifyService.png]]
----
From this screen, you can add, delete and modify services. To add a service, enter its name in the `Enter new Service Name` field and click `Add Service`. To modify a service, select the service from the drop-down box and then check or uncheck the boxes next to each duration to specify for what durations the service can be performed. To delete the service, click the `Delete existing service` button after selecting it from the drop-down box.

 ### Upload banner
[[https://github.com/jonbutler8/septimages/blob/master/v2/banner.png]]
----
Click this button to customize the banner image that appears on the left of screens for both the business owner and customers. 

 ### Change business hours
[[https://github.com/jonbutler8/septimages/blob/master/v2/businessHours.png]]
----
From here, you can set the business hours of your business, assigned in 30 minute blocks from `00:00` to `23:30`. Click a cell to either add or remove a business half-hour. A blue colored cell indicates that the business is open during that slot, while an empty cell indicates that it is closed. You can also hold click and mouse over multiple cells to toggle them all at the same time. 
 
 ### Add an employee
[[https://github.com/jonbutler8/septimages/blob/master/images/addEmployee.png]]
----
 On this screen, you can insert a new employee into the system by filling out the form and clicking `create`. To create an employee both fields must be filled out with valid names. A name is considered to be valid if it consists of letters only.


### Change employee work times
[[https://github.com/jonbutler8/septimages/blob/master/v2/workingTimes.png]]
----
From here, you can set each employee's weekly working hours, assigned in 30 minute blocks from `00:00` to `23:30`. Non-business hours will appear disabled. In order to change an employee's hours:
 -  select an employee from the `Employee` box on the top right
 -  A table representing the employee's hours from Monday to Sunday will appear
 -  Click a cell to either schedule or unschedule the employee working during that time slot. A blue colored cell indicates that the employee is scheduled to work during that time, while an empty cell indicates that they are not scheduled. Dark shaded grey cells indicate non-opening hours. Like with business hours, you can also hold click and mouse over multiple cells to toggle them all at the same time. 

 ### Change employee service availability
[[https://github.com/jonbutler8/septimages/blob/master/v2/serviceToggle.png]]
----
From here, you can set which services each employee performs, so customers can select from them when they make bookings. In order to use this screen:
 -  select an employee from the `Select an Employee` box on the top right
 -  A list of services with checkboxes will appear
 -  Click a checkbox next to a service to specify that the employee either does or does not perform the corresponding service.


### Create new booking
[[https://github.com/jonbutler8/septimages/blob/master/v1/CObooking.png]]

From here, you can create a booking for a user who is calling over the phone. Because they may not have an account, they will instead be specified with a name and phone number. If they later choose to create an account, these details will be linked. For more details on the create an account process, see the customer section.


### View bookings summary
[[https://github.com/jonbutler8/septimages/blob/master/images/bookingsSummary.png]]
----

This screen shows all bookings for the last month. Bookings cannot be changed here, but can be in the following function. 


### View/change new bookings
[[https://github.com/jonbutler8/septimages/blob/master/images/newBookings.png]]
----

This screen shows bookings for the next week. Each booking can be modified or deleted by clicking the buttons beside each booking. For details modifying a booking, see the customer section on **Make new booking**.



 ## Customer Functionality
[[https://github.com/jonbutler8/septimages/blob/master/images/customerHome.png]]
----

If you log in as customer, you are presented with this menu. Both options are available. To proceed to either screen, click the appropriate button.


### View My Bookings
[[https://github.com/jonbutler8/septimages/blob/master/v1/viewMyBookings.png]]

This screen is similar to **View bookings summary** for the business owner, with the difference that it shows bookings past and future but only for the current customer. 


 ### Making a new booking / Editing a booking
__Note: the following process is the same as is used by a business owner to edit bookings__
#### Date selection
[[https://github.com/jonbutler8/septimages/blob/master/images/newbooking1.png]]
----
The first step of creating a new booking requires you to select a date to schedule the booking on. Turning on `Require this date` will only allow you to schedule a booking for the specific date you select, while turning it off will allow you to view adjacent dates if your chosen date has no times available or no times that are convenient. 



#### Service selection
[[https://github.com/jonbutler8/septimages/blob/master/images/newbooking2.png]]
----

The next step requires you to select the service you wish to book. Some services have multiple possible lengths. Your booking duration will be equal to the length of the service you select.  Select the time of the service you choose in order to proceed with your booking. At any time, you can select `Back` to go back to the previous screen and revise your decision.



#### Finalise booking
[[https://github.com/jonbutler8/septimages/blob/master/v2/newbookingC.png]]
----

This screen allows you to finalise your booking by specifying which therapist you wish to see, and choosing a date a time. Selecting the `anyone` option from the drop down menu will allow you to see available times from all therapists, while selecting a specific therapist will only show their times. To show available times, you must first choose a date for your booking by clicking the calendar icon or date field on the top right. Available times from your currently selected therapist are represented on the time bar as white blocks, while red blocks represent unavailable times. To select a time, click on an available block. It will turn blue to indicate your selection. You can also click `Next Available Day >>` and `<< Previous Available Day` to switch between dates to book. 

To finalise your booking, click `Submit` after selecting a time.

[[https://github.com/jonbutler8/septimages/blob/master/images/bookingSuccess.png]]


##Super User Functionality
------
[[https://github.com/jonbutler8/septimages/blob/master/v2/suHome.png]]

If you log in as a super user, you are presented with this menu. There is only a single option, `Register Business`. 


### Register Business
[[https://github.com/jonbutler8/septimages/blob/master/v2/businessRegister.png]]
 
This screen is used to create new business owner accounts for businesses. All fields in the form must be filled out. Tips will appear to instruct you on the correct format for each field as you type. Click `Register Business` when the form is complete. Once the business owner account has been created, it can be used to log into the system and customise its associated business.