This page will describe the guidelines that make a vision for how this code is structured, named, and what purpose it holds

This software will be described in this format
> ## Class
> Paragraph that describes the Class
> 
> ### Variables
> * **Variable 1** - TYPE
> > Description of variable 1
> * **Variable 2** - TYPE
> > Description of variable 2
> * **Variable n** - TYPE
> > Description of variable n
> ### Functions
> * [_Method Type_] **Function 1**(arg1, arg2, arg_n) -> _OUTPUT TYPE_
> > Description of function 1
> * [_Method Type_] **Function 2**(arg1, arg2, arg_n) -> _OUTPUT TYPE_
> > Description of function 2
> * [_Method Type_] **Function n**(arg1, arg2, arg_n) -> _OUTPUT TYPE_
> > Description of function n

***

## RADGUI_PROPERTYGROUP_SHELL(PropertyGroup)

### Variables
* **Domain** - str
> User defined domain where the property group resides. This should be unique to other property groups found in the same scope.

* **Scope** - str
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
* **EventID** - bpy.props.StringProperty()
> Identifies the button being clicked. This EventID gets passed to RADGUI_EVENT_MANAGER

### Functions
* **CompiledExecute**(self, Context) -> None
> Function is subject to review. Method is designed to be overwritten by child class with a dynamically generated method code when button is clicked. This function passes an event to RADGUI_EVENT_MANAGER. The structure sent is of the following.
> > * EVENT_ID - The name given to the Button that got pressed
> > * CONTEXT - The context in which this event was called
> > * OBJECT_TYPE = "BUTTON"
> > * EVENT_TYPE = "BUTTON_PRESSED"

* **execute**(self, Context) -> Any
> Executed when button is pressed. Passes logic to CompiledExecute, then returns {'FINISHED'}

***

## RADGUI_PANEL_SHELL(Panel)

### Variables
* **Content** - List[Dict[str,Any]]
>Holds the list of every rendering instruction within the Panel. 

### Functions
* **CompiledDraw**(self, Context) -> None
> Function is under review. Method is designed to be overwritten by child class with a dynamically generated method code when panel is to be drawn

* **draw**(self, Context) -> None
> Whenever Panel is to be drawn, this function gets called. Without Content, passes logic to CompiledDraw. Otherwise will get RADGUI_ENGINE to do the heavy lifting with drawing instructions.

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

