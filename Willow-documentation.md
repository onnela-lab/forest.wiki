### Author:  Greyson Liu

### Last Update Date: Feb 10, 2021

### Executive Summary:  

## Usage:  
Create summaries of calls and texts data from the Beiwe app. The master function is `willow.log_stats.log_stats_main(study_folder,output_folder,tz_str,option,time_start,time_end,beiwe_id)` and it will return a csv file for each subject in the study folder, with the ID as the filename and each summary statistic about communication logs as a column. The statistics are summarized in a daily/hourly manner based on your choice.  

- `study_folder`, string, the path of the study folder. The study folder should contain individual participant folders with subfolders `calls`,`texts` inside
- `output_folder`, string, the path of the folder where you want to save results
- `tz_str`, string, the timezone where the study is/was conducted. Please use "`pytz.all_timezones`" to check all options. For example, "America/New_York".  
- `option`, 'daily' or 'hourly' or 'both' for the temporal resolution for summary statistics.  
- `time_start`, `time_end` are starting time and ending time of the window of interest.  
     The time should be a list of integers with format [year, month, day, hour, minute, second] (default: None).    
     If `time_start` is None and `time_end` is None: then it reads all the available files.   
     If `time_start` is None and `time_end` is given, then it reads all the files before the given time.   
     If `time_start` is given and `time_end` is None, then it reads all the files after the given time.   
- `beiwe_id`: a list of beiwe IDs. If it is set to None (default), then it is a list of all available beiwe IDs in your study folder.
  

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