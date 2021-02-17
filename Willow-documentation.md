### Author:  Greyson Liu

### Last Update Date: Feb 10, 2021

### Executive Summary:  

## Usage:  
Create summaries of calls and texts data from the Beiwe app. The master function is `willow.log_stats.log_stats_main(study_folder,output_folder,tz_str,option,time_start,time_end,beiwe_id)` and it will return a csv file for each subject in the study folder, with the ID as the filename and each summary statistic about communication logs as a column. The statistics are summarized in a daily/hourly manner based on your choice.

`study_folder`: string, the path of the study folder which contains subfolders with names as Beiwe IDs.  
`output_folder`: string, the path of the folder where you want to store the csv files.  
`tz_str`: string, 
 

## Data:   
Methods can be used the calls and texts data streams, which are collected on Android phones only.

## Installation Instruction: 
`from forest import willow`

___
## Functions

## `willow.log_stats` <a name="raw"/>  

* **`willow.log_stats.log_stats_main`**: Generates csv of summary statistics (see table below) for each Beiwe user (Android phones only).

## Summary statistics <a name="summary_tbl">


|     Variable                          	|     Type     	|     Description of Variable                                                                                 	|
|---------------------------------------	|--------------	|-------------------------------------------------------------------------------------------------------------	|
|     Total_char_s                      	|              	|     The total number of characters texted by the subject.                                                   	|
|     Texting out-degree                	|              	|     The total number of unique subjects to which the subject   sent texts.                                  	|
|     Num_s                             	|              	|     The total number of texts received by the subject.                                                      	|
|     Total_char_s                      	|              	|     The total number of characters of text received by the   subject.                                       	|
|     Texting in-degree                 	|              	|     The total of unique individuals who texted to the subject.                                              	|
|     Texting reciprocity               	|              	|     The total number of times a text is received or sent to a   unique person and day without response.     	|
|     Texting responsiveness            	|              	|     The mean time before sending a text after a text is   received.                                         	|
|                                       	|              	|                                                                                                             	|
|     Number of outgoing calls          	|              	|     The total number of outgoing calls initiated by the   subject.                                          	|
|     Total outgoing call duration      	|              	|     The total amount of time spent on calls initiated by the   subject.                                     	|
|     Call out-degree                   	|              	|     The total number of unique calls initiated by the subject.                                              	|
|     Number of incoming calls          	|              	|     The total number of calls received by the subject.                                                      	|
|     Total incoming call durations     	|              	|     The total amount of time spent on calls received by the   subject.                                      	|
|     Call in-degree                    	|              	|     The total number of unique calls received by the subject.                                               	|
|     Call reciprocity                  	|              	|     The total number of times a call is received or sent to a   unique person and day without response.     	|
|     Call responsiveness               	|              	|     The mean time before initiating a call after receiving a   call.                                        	|


## References  

## Contact information for questions: 
[Email the Onnela Lab](onnela.lab@gmail.com)