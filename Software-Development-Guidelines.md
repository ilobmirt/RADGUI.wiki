This page will describe the guidelines for this software. These guidelines make a vision for how this code is structured, named, and what purpose it holds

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

## PropertyGroupShell(PropertyGroup)

### Variables

### Functions

***

## OperatorShell(Operator)

### Variables

### Functions

***

## PanelShell(Panel)

### Variables

### Functions

***

## RAD_GUI_FACTORY

### Variables
> * **dictJSONContent**
> > Description of dictJSONContent
> * **arrDynamicClasses**
> > Description of arrDynamicClasses
> * **arrManualClasses**
> > Description of arrManualClasses
### Functions
* **DrawJSONInterpreter**(source,context,dictInstructions = {})
> Description of DrawJSONInterpreter
* **BuildProperties**(cls,dictInput)
> Description of BuildProperties
* **BuildOperator**(cls,dictInput)
> Description of BuildOperator
* **BuildPanel**(cls,dictInput)
> Description of BuildPanel
* **LoadJSON**(cls,strInputJSONFile = "")
> Description of LoadJSON
* **register**(cls,arrInputClassList = [])
> Description of register
* **unregister**(cls)
> Description of unregister