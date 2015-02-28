#Introduction
This is an android-library project that assists the developers to design their UI by providing a simple and efficient way to design a screen in terms of <i><b>Colouring of Views</b></i> on the Android UI component. 

#Motivation
While designing the screens for Android UI components such as Activities/ Fragments etc. Its very tedious and a difficult task to colour the views or widgets to design the screen. Often we need to ballpark the colour of the view and flash and check. This trail and error method is time consuming!

This library provides flexibility for the developers to develop flash there code only once and can be tested to design the views quickly and efficiently.

> Its my personal Experience its really important to design the screens once the business logic is being developed in parallel. We need to get the look and feel of the screens that is being developed so that it adds value to the application

# API

The following tables summarizes the apis that can be used

| Methods                                         | Definition                                  |
| ----------------------------------------------- |:-------------------------------------------:|
| setColorRange(int startColor, int endColor)     | Defines a range of values for the views whose background will be changed. Its better to give the values in hexadecimal values. The available range is (0x000000 - 0xffffff). If no values are specified then the default range is (0x000000 - 0xffffff). Throws _InvalidColorCodeException_ if the value of one of them is negative or more than 0xffffff || align="right" |
|   resetColor()            | Defines a range of values that is used to change the color of the view.|
|   setViewForColoring(View coloringView)           | Defines a range of values that is used to change the color of the view.|
| setViewForColoring(View coloringView, int startColor, int endColor)              | Defines a range of values that is used to change the color of the view.|
|   setActionView(View actionView)            | Defines a range of values that is used to change the color of the view.|
|   public void setColorValueText(TextView colorValueTextView)           | Defines a range of values that is used to change the color of the view.|
 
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

# Usage of the library

> **This library just shows how does the your application look when a particular view/ widgets/ layouts has been given that particular color**

Any application should have a simple and catchy GUI to be successful and designing it is as important as writing the algorithm for it or the business logic. So in my view, the development team should take of business logic development, while the design team should be involved in making the efficient and simple GUI.

This library helps the designers to choose a range of colors for the views/ widgets/ layouts and change them on the fly and get the look and feel of the application.


Note: 
* Request the developers not to worry about the business logic. It just gives how the application looks!
* **This library should only be included during the development, once the colors are finalized just remove the library and build your application.**
* Only one view can be used this version of the library.(May be adapted to increase it further)

## Steps to use the library

1. Create an instance of ViewColorPalette class.
2. (Optional)Define the range for the color to be used for the view.
3. Set the view whose color needs to be tested and designed.
4. (Optional) 