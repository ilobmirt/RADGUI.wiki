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
> > Description of variable n* **Variable 1** - TYPE
> ### Functions
> * [_Method Type_] **Function 1**(arg1, arg2, arg_n) -> _OUTPUT TYPE_
> > Description of function 1
> * [_Method Type_] **Function 2**(arg1, arg2, arg_n) -> _OUTPUT TYPE_
> > Description of function 2
> * [_Method Type_] **Function n**(arg1, arg2, arg_n) -> _OUTPUT TYPE_
> > Description of function n

***

## RADGUI_PROPERTYGROUP_SHELL(PropertyGroup)
This class is designed to be a template for a custom Blender3d PropertyGroup object. This PropertyGroup can register under a custom domain in a specified scope. Currently, RADGUI_FACTORY adds the properties that make up the PropertyGroup.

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
This class is designed to be a template for a custom Blender3d Operator object. This Operator can register under a custom domain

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
This class is designed to be a template for a custom Blender3d Panel object. RADGUI_FACTORY will assign this Panel the appropriate bl_space_type and the appropriate bl_region_type. RADGUI_FACTORY will also populate Content with a dictionary representing the drawing instructions given to this panel.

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
Provides a more intelligent content based debug output for a project over a conventional python Write statement.

### Variables
* **OutputFilter** - DICT[str,int]
> This dictionary limits what kind of messages are outputted to the console. Filters are made in Key Value Pairs where the Key is a Tag and the value is the maximum value a Tag can output at. Ideally, higher values of the Tag mean more verbose output for the tag. Having no content in the output filter will mean that all messages are permitted to the console.

* **WriteTags** - DICT[str,int]
>This dictionary defines the Tags and the level they output at whenever this class is called to write messages to the console.

### Functions
* _classmethod_ **Write**(cls, Input : str) -> None
> Determines if message can be written to the console by comparing WriteTags to the OutputFilter. If so, will output the message to the console.

***

## RADGUI_ENGINE
Handles the JSON dictionary based draw commands and writes them to whatever object called them. Usually a Panel.

### Variables
_**None**_

### Functions
* _classmethod_ **Draw**(cls, Source, ContextEnvironment, Instructions : List[Dict[str, Any]] = [] ) -> None
>Does the heavy lifting of converting dictionary list instructions and turns them into Blender Python commands

* _classmethod_ **WriteOperator**(cls, Context, Command : Dict[str, Any] = {}) -> None
> Writes an Operator object to the Context based on data given to the Command

* _classmethod_ **WriteProperty**(cls, ContextObject, ContextEnvironment, Command : Dict[str, Any] = {}) -> None
> Writes a Property Object tied to a property in ContextEnvironment out to ContextObject based on data given to Command

* _classmethod_ **WriteLabel**(cls, Context, Command : Dict[str, Any] = {}) -> None
> Writes a Label object to the Context based on data given to the Command

***

## RAD_GUI_FACTORY
This class is tasked with dynamically generating the building blocks of Blender's GUI. This class also loads a single project from a JSON file.

### Variables
* **JSONContent** - DICT[str, Any] = {}
> This holds the JSON<-->Dict representation of the currently loaded RADGUI Project
* **DynamicClasses** - List[Any] = []
> These are the list of Dynamically Generated Classes made on the fly for Blender's Python Plugin system
* **ManualClasses** - List[Any] = []
> These are a list of Manually Coded Classes used in standard Blender Python Plugin Development

### Functions
* _classmethod_ **BuildProperties**(cls, Input : Dict[str, Any]) -> Any
> Returns a new and unique PropertyGroup Object from the RADGUI_PROPERTYGROUP_SHELL. This class is populated with all the properties defined in Input.

* _classmethod_ **BuildOperator**(cls, Input : Dict[str, Any]) -> Any
> Returns a new and unique Operator Object from the RADGUI_OPERATOR_SHELL. This class is customized based on what was provided in Input.

* _classmethod_ **BuildPanel**(cls, Input : Dict[str, Any]) -> Any
> Returns a new and unique Panel Object from the RADGUI_PANEL_SHELL. This class is customized based on what was provided in Input

* _classmethod_ **LoadJSON**(cls, Input : str = "") -> bool
> Loads a JSON project file into JSONContent. It then returns if it was successful or not

* _classmethod_ **Register**(cls, InputClasses : List[Any] = []) -> bool
> Takes the JSON currently loaded to create dynamic classes and takes the Traditionally created classes passed to InputClasses and registers them to Blender. It then returns if it was successful or not

* _classmethod_ **Unregister**(cls) -> bool
> Unregisters all Manual Classes and Dynamically generated classes, then returns if it was successful or not

***

## RADGUI_EVENT_MANAGER
This class ties events that occur within the Blender GUI to various functions to be called. Events are passed to this class. If the events match or are a superset of anything registered, then it will call the associated function.

### Variables
* **RegisteredEvents** - Dict[str, Dict[str, Any]] = {}
> Holds all the Registered Events that call various functions when sent to this class

* **IsStrict** - bool = False
> Determines how this class handles event registration. By default _(False)_ This class will do its best to find the method that is associated with the Module.Class.Function given to it, allowing the developer to have an easier time defining it in hand-written JSON project files. Setting this to true means either the exact function defined is retrieved or nothing will be found.

### Functions
* _classmethod_ **AddEvent**(cls, MethodID : str, InputEvents : List[Dict[str, Any]]) -> None
> Adds an event tied to a function defined in MethodID. If it already exists, will append to it. The events tied to the function are optimized to be the smallest set of unique events that are not supersets of other events in the list.

* _classmethod_ **RemoveEvent**(cls, MethodID : str, InputEvents : List[Dict[str,Any]] = []) -> None
> Removes the Registry from Registered Events based on MethodID. If InputEvents are defined, just removes the Events in that list from the registry under MethodID

* _classmethod_ **HandleEvent**(cls, InputEvent : Dict[str, Any]) -> None
> Compares the InputEvent Call to the collection of Registered Events. If one of the registered events finds itself as a subset of InputEvent, then the associated method will get called passing the InputEvent to those functions.