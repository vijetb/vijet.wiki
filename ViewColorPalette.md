#Introduction
This is an android-library project that assists the developers to design their UI by providing a simple and efficient way to design a screen in terms of <i><b>Colouring of Views</b></i> on the Android UI component. 

#Motivation
While designing the screens for Android UI components such as Activities/ Fragments etc. Its very tedious and a difficult task to colour the views or widgets to design the screen. Often we need to ballpark the colour of the view and flash and check. This trail and error method is time consuming!

This library provides flexibility for the developers to develop flash there code only once and can be tested to design the views quickly and efficiently.

> Its my personal Experience its really important to design the screens once the business logic is being developed in parallel. We need to get the look and feel of the screens that is being developed so that it adds value to the application

# API

The following tables summarises the apis that can be used
 
**public void setColorRange(int startColor, int endColor)**

Defines the range of values for the views whose background needs to be tested. Better to give the values in terms of Hex values as it will be in sync with the value of the colors in Android world. The possible range of values (0x000000 - 0xffffff). Throws InvalidColorCodeException if the values are negative or beyond the accepted range.

Setting the color range is optional! If the color range is not set, by default it is set as (0x000000 - 0xffffff).
 
For Example:

```java
     colorPalette.setColorRange(0xff0000, 0xffffff);
     colorPalette.setColorRange(0xc3c3c2, 0x1c34c3);
     colorPalette.setColorRange(0x746464, 0xccccaa);
```
**public void resetColor();**

Method reset the color on the coloring view. The color value of the coloring view is set to the values that is set in the setColorRange(..) or setViewForColoring(View coloringView, int startColor, int endColor) if set or are called to the default range values.

For Example:
```java
     colorPalette.resetColor();
```

**void setViewForColoring(View coloringView)**

Method sets the coloring view whose background color will be changed. Throws a InvalidViewException if the view is null.

For Example:
```java
     colorPalette.setViewForColoring(coloringView); // coloring view can be any view
```

**void setViewForColoring(View coloringView, int startColor, int endColor)**

Method that sets the view and range of the colors. Throws InvalidViewException if coloringView is null, InvalidColorCodeException if the color value is negative or above the accepted range.

For Example:
```java
     colorPalette.setViewForColoring(coloringView, #564543, #ff0000); // coloring view can be any view
```

**void setActionView(View actionView)**

Sets the ActionView for the coloringView. This is optional. If the action view is set, then for each click on the actionView, the color of the coloring will be changed. If not set, by default, the action view is set on the coloringview itself (i,e if the actionView is not set then just click on the coloringView and the color will change by itself)

For Example:
```java
     colorPalette.setActionView(btnView); // action view for the coloring view
```

**void setColorValueText(TextView colorValueTextView)**

Sets the textview to display the value of the current color on the coloring view. Throws InvalidViewException if colorValueTextView is null.

For Example:
```java
     colorPalette.setColorValueText(mTextviewColorValue); // TextView that is displays the value of the current color
```
 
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