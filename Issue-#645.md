# Bug: Timezone feature does not work #645 
* [https://github.com/project-travel-mate/Travel-Mate/issues/645](https://github.com/project-travel-mate/Travel-Mate/issues/645)

When the selected timezone is clicked, it takes the user to search the timezone but when the country is inserted it doesn’t work. 

Steps To Reproduce: 

* Launch the app.
* Click on the menu icon.
* Scroll to utilities.
* Scroll down and click on the world clock.
* Select timezone.
* Note the bug.

## Expected Behaviour

It was expected by the users to be able to select the timezone of their country when clicked. 

Screen Recording Of The Bug:

[Screen Record](https://youtu.be/UFTV9LxXLAo)

## Importance of the bug 

This bug doesn’t allow users with old smartphones, specifical users with Android API lower than 24, to use this feature of the app, so this bug needed to be solved as soon as possible since it provokes an error on the times and dates making the app to provide wrong values and calculations to the user.

## Fix #645: Timezone Feature Fixed In TimezoneListViewActivity.java 

* [https://github.com/project-travel-mate/Travel-Mate/pull/658](https://github.com/project-travel-mate/Travel-Mate/pull/658)

## Description

Since the problem was because the TimeZone Class utilized was only available for Android phone that has Android API 24 or higher(as we can see in the android documentation [https://developer.android.com/reference/android/icu/util/TimeZone](https://developer.android.com/reference/android/icu/util/TimeZone)), we needed to add a different way to get the timezones for the lower android API (<24).

After some searches in the documentation, we found out that there is another Timezone class from Java, that works from Android API 1([https://developer.android.com/reference/java/util/TimeZone?hl=en](https://developer.android.com/reference/java/util/TimeZone?hl=en)), but of course with fewer methods to work with.
So instead of working with the class Locale to get the ISO countries, we worked with the IDs of timezones already provided by the timezone class from Java, and work with that IDs to get the timezone information, and utilized the same method already existent on the project to display the timezone. 

Below we can see the changes that were implemented on the code:

![](https://i.imgur.com/zao0TzJ.png)

## Type Of Change

Bug Fix (non-breaking change which fixes an issue).

## Test Method

We used two smartphones to test the changes made to the project. Note that one of the devices had  Android API 21 and another had Android API 23, both were good to test this specific problem. 

The test made was doing the same steps as specified before, but this time it worked.

## UML

![](https://i.imgur.com/t6tL54O.png)





