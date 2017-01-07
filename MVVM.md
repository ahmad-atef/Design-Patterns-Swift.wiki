# MVVM
It's Model-View-ViewModel pattern, it's the reworded version from the famous pattern MVC. Basically this pattern comes from Microsoft specificallyin WPF platform.

## What is Problem with MVC ?
Did you ever have a View Controller with more that 1000 line of code and you want to make a change on it ? What are you doing ? You start looking in ViewDidLoad and then navigate to whatever methods you are calling and finally you catch the method that's need the update, you made your change finally and BOOM!! every thing is based on that functions then you have to debug each method and fix the issues that the update made both on UI and Data. So you have to deal with the UI Logic like updating Labels, table Views,... also the Data Logic which is the Data sources even it's filled from Local or Remote APIs.

This View Controller is named a [[ MASSIVE CONTROLLER ]] !
 
This is the Problem, the View Controller have two functionality, the UI and DATA , this is basically violates the Responsibility Separation Principle. This is the Problem. and because the mobile development is growing very fast, we didn't have a lot of time to enhance our Code to make it easy to read, reason out, update, extend, testable and organized.