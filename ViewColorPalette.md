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
|setColorRange(int startColor, int endColor)     | Defines a range of values for the views whose background will be changed.|
|resetColor()            | Resets the values of the colors|
|setViewForColoring(View coloringView)           | Sets the View for Coloring|
|setViewForColoring(View coloringView, int startColor, int endColor)              | Set the view for Coloring along with the color range|
|setActionView(View actionView)            | View that is used change the color of the Coloring view upon click|
|void setColorValueText(TextView colorValueTextView)           | TextView that shows the current color applied to the coloring view|
 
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
```java
{
    ViewColorPalette colorPalette = new ViewColorPalette();
}
```
2. (Optional)Define the range for the color to be used for the view.
```java
{
    colorPalette.setColorRange(0xff0000, 0xffffff);
}
```
3. Set the view whose color needs to be tested and designed.
```java
{
  ...
     coloringView = findViewById(R.id.coloringView); // the view that will be tested for different color.
     colorPalette.setViewForColoring(coloringView);
  ...
}
```
4. (Optional) Set action view.
```java
{
  ...
      colorPalette.setActionView(parentLayout);// parentLayout can be any view
  ...
}
```
5. (Optional) Set the TextView to know the coloring.
```java
{
  ...
       colorPalette.setColorValueText(mTextView);// textview that displays the value of the current color
  ...
}
```
6. Build your  app and tap on the action view if set or on the coloring view.

```java
{
        ...
        ...
        parentLayout = (RelativeLayout)findViewById(R.id.parentView);
        view = findViewById(R.id.coloringView);
        mTextView = (TextView) findViewById(R.id.colorValue);

        colorPalette = new ViewColorPalette();
        colorPalette.setColorRange(0xff0000, 0xffffff);
        colorPalette.setViewForColoring(view);
        colorPalette.setActionView(parentLayout);
        colorPalette.setColorValueText(mTextView);
        ... 
        ...
       // thats it, build your app! And click on the actionView and set the color
}
```

#Feedback
Please feel free to leave your feedback, that encourages me to work further.