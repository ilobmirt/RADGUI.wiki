This page will describe the guidelines that make a vision for how this code is structured, named, and what purpose it holds

This software will be described in this format
> ## Class
> Paragraph that describes the Class
> 
> ### Variables
> * **Variable 1**
> > Description of variable 1
> * **Variable 2**
> > Description of variable 2
> * **Variable n**
> > Description of variable n
> ### Functions
> * **Function 1**(arg1, arg2, arg_n)
> > Description of function 1
> * **Function 2**(arg1, arg2, arg_n)
> > Description of function 2
> * **Function n**(arg1, arg2, arg_n)
> > Description of function n

***

## RADGUI_PROPERTYGROUP_SHELL(PropertyGroup)

### Variables
* **Domain** - STRING
> User defined domain where the property group resides. This should be unique to other property groups found in the same scope.

* **Scope** - STRING
> This defines where the property group is associated with.

> > * SCENE
> > * OBJECT

> Values of the properties in the property group will change if the scope is changed. If set to SCENE, then the scope will change when the SCENE is changed. If set to OBJECT, then the scope will change when the selected object is changed.

### Functions
* _staticmethod_ **PropertyUpdate**(Object, Context, PropertyName) -> None
> Called when a property's value is changed. Passes a structure to RADGUI_EVENT_MANAGER
> > * EVENT_ID - The name of the Property that updated
> > * EVENT_CLASS - The property object itself
> > * CONTEXT - The context in which this event was called
> > * OBJECT_TYPE = "VARIABLE"
> > * EVENT_TYPE = "VARIABLE_CHANGED"
> > * VALUE - The current value of the updated property

* _classmethod_ **register**(cls) -> None
> Adds this class to the domain and scope

* _classmethod_ **unregister**(cls) -> None
> Removes the class from the domain and scope

***

## RADGUI_OPERATOR_SHELL(Operator)

### Variables

### Functions

***

## RADGUI_PANEL_SHELL(Panel)

### Variables

### Functions

***

## RADGUI_CONSOLE

### Variables

### Functions

***

## RADGUI_ENGINE

### Variables

### Functions

***

## RAD_GUI_FACTORY

### Variables

### Functions

***

## RADGUI_EVENT_MANAGER

### Variables

### Functions

