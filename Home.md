Welcome to the forest wiki!

forest is the ...package by .... Subpackages...trees...

_
## Table of Contents
1.  [Documentation](#doc)
2.  [Expected input data](#eip)
3.  [Output & available summary statistics](#oas)
	* [GPS](#gps)
	* [Call & text logs](#ctl)
	* [Surveys](#sur)
	* [Based on multiple data streams](#bom)
4.  [Information for contributors](#ifc)
	* [GitHub](#git)
	* [When working on your tree](#wwo)
	* [Code review](#rev)
	* [Tree name](#trn)
5.  [Other resources](#ore)

# Documentation <a name="doc"/>

For documentation of the trees, see:
- Jasmine: [[documentation here | Jasmine documentation]]
    - Location data imputation and mobility summary statistics
    - Input: GPS data
- Willow: [[documentation here | Willow documentation]]
    - Call log and text log summary statistics 
    - Input: call/text log ([[from Android phones only|https://github.com/onnela-lab/beiwe/wiki/Passive-Data#Phone_Call_Log_Data_Android_Only]])
- Poplar: [[documentation here |Poplar documentation]] and [[example code here |Poplar example code]]
    - Various common functions for data preparation, mainly used by other trees (e.g. time zone conversion, reading/writing)

# Expected input data <a name="eip"/>

Explain how typical Beiwe data looks (study > participant > data_stream; sensors in on and off cycles, etc.). Mention that the methods are potentially useful for data generated differently too, but that that may require changes to the code.

Did you know you can use Python to download Beiwe data even more conveniently than from the portal? Download mano and follow these instructions here: https://github.com/harvard-nrg/mano

# Output & available summary statistics <a name="oas"/>

## GPS <a name="gps"/>

## Call & text logs] <a name="ctl"/>

## Surveys <a name="sur"/>

## Based on multiple data streams <a name="bom"/>


# Information for contributors <a name="ifc"/>

Contribute a subpackage (hereafter 'tree') 

- [[forest naming conventions | Forest Naming Conventions]]
- [[try / except catches: best practices | Try Except Catches]]
- [[the logging module|Logging Guidelines]] 

## Github <a name="git"/>

First, create a feature branch for your work:
*instructions here*
Push to develop
*instructions here*
Push to master
*instructions here*

## When working on your tree <a name="wwo"/>

For maximum happiness of the end users, we would like to point you to [[forest naming conventions | Forest Naming Conventions]]. When analyzing digital phenotyping data, we recommend you to use the [[the logging module|Logging Guidelines]] to record what happens (...and what fails...) during analyses. No worries, we have prepared some code snippets for you to use.

## Code review <a name="rev"/>


## Tree name <a name="trn"/>

When you've finalized your contribution (hereafter 'tree'), you can decide on a name for your tree. Please keep our [[tree naming conventions and reserved trees|Tree Naming conventions]] in mind.

# Other resources <a name="ore"/>
You may consider various other resources, for example if you:
* Want to know more about the [Beiwe platform for smartphone data collection, see the Beiwe Wiki](https://github.com/onnela-lab/beiwe/wiki)
* Want to read our blog and find out about new Forest features *link here*