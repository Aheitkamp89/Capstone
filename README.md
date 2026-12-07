# Capstone
Vacation App
Author: Alexandra Heitkamp
Course: Capstone Project

Title: Middle Earth Vacations

Purpose: This application is used to create lists of vacations and excursions that the user can enter.
For each vacation, a start date, end date, and hotel can be saved, as well as associated vacations. 
Vacation alerts and a sharing function are also available on the application. 

Directions:

The application starts at the main activity and upon clicking on the enter button, the user is directed to the 
Vacation List page where a list of user added vacations are displayed. To add a new vacation, a user can select
the plus "+" button at the bottom right of the screen, which will take the user to the Vacation Details page. In this page, a user 
can enter a title, start date, end date, and hotel. If a date entered is in an incorrect format, or a start date entered is 
after an end date, a validation check will display a toast message to alert the user of the error. 
There are also buttons to Save, Alert, or Add Excursion at the bottom of the screen. For a new vacation, the delete button will not be visible yet. 
The sharing feature is available through the action overflow menu in the top right corner of the screen on the vacation details screen. 
The vacation must be saved first in order to set up an alert or to add excursions to a vacation.

A vacation can be updated by clicking on the vacation title in the Vacation List page. After clicking on a vacation title,
the user will be directed to the Vacation Details screen. When deleting a vacation, if the vacation has any associated excursions, 
a validation check will display a toast to the user which states that the vacation cannot be deleted with associated excursions. 
Excursions are added to a vacation using the Add Excursion button at the bottom of the Vacation Details screen which directs a user to the
Excursion Details page. This page includes text input fields for an excursion title and excursion date. If an excursion date entered is not 
in the correct format, or is not within the start and end dates of the associated vacation, a toast message will alert the user 
of this error. The excursions for each vacation will be displayed in the Vacation Details page once saved, and can be updated or
deleted by clicking on the title name of the excursion on the associated vacation details page.

A search and report function can be accessed through the overflow menu on the Vacation lists screen. In the seach and reports screen, a user can genereate reports by selecting start and end date pickers. A list of vacations in the selected range will then be displayed as well as the total number of vacations found, and a time stamp. 

Android Version to which APK is Deployed: Android 17 (API Level 37.1), Pixel 10a emulator

