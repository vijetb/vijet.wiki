#Introduction
This is an android-library project that assists the developers to design their UI by providing a simple and efficient way to design a screen in terms of <i><b>Colouring of Views</b></i> on the Android UI component. 

#Motivation
While designing the screens for Android UI components such as Activities/ Fragments etc. Its very tedious and a difficult task to colour the views or widgets to design the screen. Often we need to ballpark the colour of the view and flash and check. This trail and error method is time consuming!

This library provides flexibility for the developers to develop flash there code only once and can be tested to design the views quickly and efficiently.

> Its my personal Experience its really important to design the screens once the business logic is being developed in parallel. We need to get the look and feel of the screens that is being developed so that it adds value to the application

# Configuring the Application to use the Library 
To use this library, follow the steps:<\n>
Clone the repository and checkout the project. 
```
git clone https://github.com/vijetb/vijet.git
```
On Android Studio

1. Copy the folder named _**viewcolorpalette**_ into your project
2. Modify your build.gradle to include this library project under dependencies
```groovy
dependencies {
    ...
    ...
    compile project(':viewcolorpalette');
}
```
3. Clean Build and Sync your projects