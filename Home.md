Welcome to the forest wiki!

forest is the ...package by .... Subpackages...trees...

_
## Table of Contents
1.  [Documentation](#doc)
2.  [Expected input data](#eip)
3.  [Output & available summary statistics](#)
	* [GPS](#)
	* [Call & text logs](#)
	* [Surveys](#)
	* [Based on multiple data streams](#)
4.  [Information for contributors](#)
	* [GitHub](#)
	* [When working on your tree](#)
	* [Code review](#)
	* [Tree name](#)



# Documentation

For documentation of the trees, see:
- Jasmine: [[documentation here | Jasmine documentation]]
    - Location data imputation and mobility summary statistics
    - Input: GPS data
- Willow: [[documentation here | Willow documentation]]
    - Call log and text log summary statistics 
    - Input: call/text log ([[from Android phones only|https://github.com/onnela-lab/beiwe/wiki/Passive-Data#Phone_Call_Log_Data_Android_Only]])
- Poplar: [[documentation here |Poplar documentation]] and [[example code here |Poplar example code]]
    - Various common functions for data preparation, mainly used by other trees (e.g. time zone conversion, reading/writing)

# Expected input data

Explain how typical Beiwe data looks (study > participant > data_stream; sensors in on and off cycles, etc.). Mention that the methods are potentially useful for data generated differently too, but that that may require changes to the code.

# Output & available summary statistics

## GPS

## Call & text logs]

## Surveys

## Based on multiple data streams


# Information for contributors

Contribute a subpackage (hereafter 'tree') 

- [[forest naming conventions | Forest Naming Conventions]]
- [[try / except catches: best practices | Try Except Catches]]
- [[the logging module|Logging Guidelines]] 

## Github

First, create a feature branch for your work:
*instructions here*
Push to develop
*instructions here*
Push to master
*instructions here*

## When working on your tree

For maximum happiness of the end users, we would like to point you to [[forest naming conventions | Forest Naming Conventions]]. When analyzing digital phenotyping data, we recommend you to use the [[the logging module|Logging Guidelines]] to record what happens (...and what fails...) during analyses. No worries, we have prepared some code snippets for you to use.




## Code review


## Tree name

When you've finalized your contribution (hereafter 'tree'), you can decide on a name for your tree. Please keep our [[tree naming conventions and reserved trees|Tree Naming conventions]] in mind.

# Other resources
You may consider various other resources, for example if you:
* Want to know more about the [Beiwe platform for smartphone data collection, see the Beiwe Wiki](https://github.com/onnela-lab/beiwe/wiki)
* Want to read our blog and find out about new Forest features *link here*