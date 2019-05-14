# Bug: (Bug found in Tavel-Mate version 5.5.0) the application is crash when I try to change the username #649

* [https://github.com/project-travel-mate/Travel-Mate/issues/649](https://github.com/project-travel-mate/Travel-Mate/issues/649)

The application crashes when the user tries to change the username on the profile page.

Steps To Reproduce:

* Have the latest app version downloaded.
* Open the app.
* Go to profile.
* Click on edit icon of username.
* Enter the new username.
* Click on the save button.

## Expected Behaviour 

The user was expecting that the username should be changed on an easy and quick way. 

## Recording of the bug 
 ![https://user-images.githubusercontent.com/50115498/57009407-3ee0a480-6bab-11e9-88dd-08a3c0577b5e.gif](https://user-images.githubusercontent.com/50115498/57009407-3ee0a480-6bab-11e9-88dd-08a3c0577b5e.gif)

## Importance Of The Bug

One of the most important features of the profile page is the possibility of editing the user name. This bug blocks the users from doing it which has a great impact on the user interaction and experience.

## Fix #649: Change Username Bug

* [https://github.com/project-travel-mate/Travel-Mate/pull/658](https://github.com/project-travel-mate/Travel-Mate/pull/658)

## Description

The problem here was that the project had this name change prepared to get two or more names, but never prepared to expect only one name. The solution here could be changing all the way they have done this, to be prepared for all these situations or stick with the plan of the project that is to be prepared to receive at least two names, but instead of crashing the app, show an alert to the user that he needs to put at least two names. 

The solution had in mind that they could want that in that way, so we figure it out a way to not crash it. We use the try catch on the part of the code was the project get the values from the menus to the variables. When it goes wrong, the project catches the exception, and handle it. In this case, we reset the menu and the progress bar to the original values, because when it's made the edit request of the name, it shows a progress bar, over the input menu, waiting for the answer, and if the request is never made it would be there forever, that’s why we needed to reset it.


### Below we can see the changes that were implemented on the code:
![](https://i.imgur.com/2rvHOBi.png)
![](https://i.imgur.com/Yigno7g.png)
![](https://i.imgur.com/cH7MQeJ.png)

## Type Of Change

Bug Fix (non-breaking change which fixes an issue).

## Test Method

We used three smartphones to test the changes. One with Android API 27, another with Android API 21, and last one with Android API 23.

## UML

![Imgur](https://i.imgur.com/KxcBLD9.jpg)
