In Qt C++, stylesheets are used for defining the appearance of widgets and controlling their visual presentation. Stylesheets in Qt follow a syntax similar to CSS (Cascading Style Sheets), making it easier for developers familiar with web development to apply styles in their Qt applications.  

Here's a brief overview of how to use stylesheets in Qt:   

# Applying Stylesheets

You can apply a stylesheet to a Qt widget using the `setStyleSheet` method. This method takes a string argument containing the stylesheet rules.  
```c++
#include <QApplication>
#include <QPushButton>

int main(int argc, char *argv[]) {
    QApplication app(argc, argv);

    QPushButton button("Click me!");
    button.setStyleSheet("background-color: red; color: white;");

    button.show();

    return app.exec();
}
```
In the above example, a simple Qt application is created with a QPushButton styled using a stylesheet. The `setStyleSheet` method is used to set the background color to red and the text color to white.  

# Stylesheet Syntax

The syntax for Qt stylesheets is similar to CSS, but with some differences. Here are a few examples:  

- **Selectors:** Specify the target widget or set of widgets to style. For example, **QPushButton** targets all QPushButton instances.
```cpp
QPushButton {
    /* Styles for all QPushButton instances */
}
```
- **Properties:** Define the style properties for the selected widgets.    
```cpp
QPushButton {
    background-color: red;
    color: white;
}
```
- **Pseudo-States and Subcontrols:** Define styles for different states of the widget, such as `:hover` for mouse-over or `:checked` for a checked state.   
```cpp
QPushButton:hover {
    background-color: lightcoral;
}

QCheckBox:checked {
    color: green;
}
```
- **Box Model:** Define spacing and size properties using the box model.   
```cpp
QPushButton {
    padding: 10px;
    border: 2px solid black;
    border-radius: 5px;
}
```
# Dynamic Styling  
You can dynamically change the stylesheet at runtime by calling `setStyleSheet` again with a new stylesheet string.     
```cpp
button.setStyleSheet("background-color: blue; color: yellow;");
```
----------------------------------

Stylesheets in Qt support a variety of properties that you can use to customize the appearance of widgets. Below are some commonly used properties along with a brief explanation of each:    

1- **Color Properties:**    

`color:` Text color.    
`background-color:` Background color.   
`border-color:` Border color.   
```cpp
QPushButton {
    color: white;
    background-color: blue;
    border-color: black;
}
```
2- **Font Properties:**  

`font-family:` Font family.   
`font-size:` Font size.    
`font-weight:` Font weight.   
```cpp
QLabel {
    font-family: Arial;
    font-size: 14px;
    font-weight: bold;
}
```
3- **Margin and Padding Properties:**   

`margin:` Outer spacing.   
`padding:` Inner spacing.  
```cpp
QWidget {
    margin: 10px;
    padding: 5px;
}
```
4- **Border Properties:**    

`border:` Combination of border-width, border-style, and border-color.   
`border-width:` Border width.   
`border-style:` Border style (e.g., solid, dashed).   
`border-radius:` Border radius for rounded corners.  
```cpp
QPushButton {
    border: 2px solid black;
    border-radius: 5px;
}
```
5- **Size Properties:**

`width:` Width of the widget.   
`height:` Height of the widget.    
```cpp
QLineEdit {
    width: 200px;
    height: 30px;
}
```
6- **Alignment Properties:**  

`text-align:` Horizontal text alignment.   
`vertical-align:` Vertical text alignment.      
```cpp
QLabel {
    text-align: center;
    vertical-align: middle;
}
```
7- **Visibility and Opacity Properties:**   

`visibility:` Show or hide the widget.   
`opacity:` Opacity level.   
```cpp
QProgressBar {
    visibility: hidden;
    opacity: 0.7;
}
```
8- **Background Image:**   

`background-image:` URL of the background image.
```cpp
QWidget {
    background-image: url('background.jpg');
}
```
9- **Pseudo-States:**   

`:hover:` Mouse-over state.  
`:pressed:` Mouse-pressed state.   
`:checked:` Checked state for checkable widgets.  
`:disabled:` Disabled state.      
```cpp
QPushButton:hover {
    background-color: lightblue;
}

QCheckBox:checked {
    color: green;
}
```
10- **Combining Properties:**   

Multiple properties can be combined into a single rule.   
```cpp
QPushButton {
    background: lightcoral;
    border: 1px solid darkred;
    color: white;
}
```
---------------------
## Example1:
set stylesheet for btn object that is pushbutton:
```cpp
#btn {
    background-color: rgb(125, 255, 65);
    color: rgb(170, 0, 0);
    border: 2px solid #4CAF50;
    border-radius: 15px;
}

#btn:hover {
    background-color: black;
    border: 5px solid #45a049;
}

#btn:pressed {
    background-color:yellow;
    border: 1px solid #45a049;
}
```
## Example2:
set all pushbutton that is on a same group:
click on group object and write this for stylesheet:
```cpp
QPushButton {
    /* Styles for all QPushButton instances */
	background-color: yellow;
}
```