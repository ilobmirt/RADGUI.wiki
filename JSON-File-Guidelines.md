The RADGUI library makes use of JSON Files to create dynamic and flexible user interfaces for every Blender Python project. To do this, there are guidelines to the structure of these files.

For general guidelines on the JSON file format, see [w3schools - JSON](https://www.w3schools.com/js/js_json_intro.asp)


***
## ITEM TYPES

There are 4 Types of items within a JSON file used by the RADGUI library.
These items are defined through the **TYPE** property

* CONFIG / CONFIGURATION / SETTINGS
* PANEL
* PROPERTIES
* OPERATOR

***
## CONFIG / CONFIGURATION / SETTINGS
This type of item specifies the behavior of the program.

* ### TYPE - STRING
Should equal "CONFIG", "CONFIGURATION", or "SETTINGS"

* ### CONSOLE_FILTER - DICT[STRING:NUMBER]
Limits the output of RADGUI_CONSOLE debug output to only include the provided tags within the supplied detail level. Higher Numbers allow for more detailed console output from that tag

* ### EVENTS - DICT[STRING:ANY]
This defines for RADGUI_EVENT_MANAGER what events will be tied in with the functions that are meant to handle them. So that whenever parts of the interface are interacted with in the GUI, the event manager can intelligently pass the information of the event to the function
> * **STRICT - BOOLEAN (FALSE)**
>
> By default (False), RADGUI_EVENT_MANAGER will do its best to find every function that matches the name given to it. This helps for those writing out JSON files by hand rather than generating the references by program. With STRICT being True, the reference to the function has to be exact. There also has to be exactly one function found with this reference otherwise registering the event will fail.
>
> * **ASSOCIATIONS - DICT[STRING:LIST[DICT[STRING:ANY]]]**
>
>Each key in this dictionary is a reference to the function that will handle the event. Its format is "MODULE.CLASS.FUNCTION". The Value associated with the key is a list of dictionaries that define the events that would call that function. If one of the dictionaries in that list is a subset or a perfect match of the event passed to RADGUI_EVENT_MANAGER, the function would get called

***
## PANEL
This type of item defines a panel object and what is drawn on that panel.

* ### TYPE - STRING
Should equal "PANEL"

* ### SPACE - STRING
Defines the location where this panel is located.
> { "EMPTY", "VIEW_3D", "IMAGE_EDITOR", "NODE_EDITOR", "SEQUENCE_EDITOR", "CLIP_EDITOR", "DOPESHEET_EDITOR", "GRAPH_EDITOR", "NLA_EDITOR", "TEXT_EDITOR", "CONSOLE", "INFO", "TOPBAR", "STATUSBAR", "OUTLINER", "PROPERTIES", "FILE_BROWSER", "PREFERENCES" }

* ### REGION - STRING
Defines the region where the panel is going to be used in
> { "WINDOW", "HEADER", "CHANNELS", "TEMPORARY", "UI", "TOOLS", "TOOL_PROPS", "PREVIEW", "HUD", "NAVIGATION_BAR", "EXECUTE", "FOOTER", "TOOL_HEADER" }

* ### LABEL - STRING
Defines the Message found in the panel Header

* ### CONTENT - LIST[DICT[STRING, ANY]]
This is a list of instructions for RADGUI to interpret and render on the panel

***
## PROPERTIES
This type of item defines a property group object where a collection of variables meant for user interaction can be stored.

* ### TYPE - STRING
Should equal "PROPERTIES"

* ### DOMAIN - STRING
Represents the name of the domain the variables are referenced

* ### SCOPE - STRING
Variables defined within this structure will be tied to something in the project.

- - **SCENE:** the variables will be associated with the current scene. Perfect for more global variables a user can work with in the UI.

- - **OBJECT:** the variables will be associated with the currently selected object and will change based on which object is selected

* ## CONTENT - LIST[DICT[STRING:ANY]]
This defines all the variables associated with the properties group. Each Dictionary defining a variable.

> **NAME - STRING**  
>The name of the variable within the property.
>
> **TYPE - STRING**  
>The type associated with the  variable.  
> > { "STRING", "INTEGER", "FLOAT", "BOOL" }

***
## OPERATOR
This type of item defines a style of button used in the project interface.

* ### TYPE - STRING
Should equal "OPERATOR"

* ### TEXT - STRING
Represents the default text of any button made with this default button template

* ### DOMAIN - STRING
Used for referencing the Operator definition in the file
Operators are referenced through "DOMAIN.CLASS"

* ### CLASS - STRING
Used for referencing the Operator definition in the file
Operators are referenced through "DOMAIN.CLASS"

