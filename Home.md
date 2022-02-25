## Table of Contents
1. [Welcome to the Forest documentation](#welcome)
2.  [Forest trees](#doc)
3.  [Expected input data](#eip)
4.  [Output & available summary statistics](#oas)
	* [GPS](#gps)
	* [Call & text logs](#ctl)
	* [Surveys](#sur)
	* [Based on multiple data streams](#bom)
5.  [Information for contributors](#ifc)
	* [GitHub](#git)
	* [When working on your tree](#wwo)
	* [Code review](#rev)
	* [Tree name](#trn)
6.  [Other resources](#ore)

Last edited: Feb 11, 2022 

# Welcome to the Forest documentation <a name="welcome"/>

Forest is a library for analyzing smartphone-based high-throughput digital phenotyping data collected with the [Beiwe platform](https://www.beiwe.org/). Forest implements methods as a Python 3.8 package. Forest is integrated into the Beiwe back-end on AWS but can also be run locally. 

# Forest trees <a name="doc"/>

Forest structure is based in subpackages, or *trees*, each of which addresses a specific area of analytics. 

- **Jasmine**: [[documentation here | Jasmine documentation]]
  - Location data imputation and mobility summary statistics
  - Input: GPS data
  - Current maintainer: Marta Karas
- **Willow**: [[documentation here | Willow documentation]]
  - Call log and text log summary statistics 
  - Input: call/text log ([[from Android phones only|https://github.com/onnela-lab/beiwe/wiki/Passive-Data#Phone_Call_Log_Data_Android_Only]])
- **Poplar**: [[documentation here |Poplar documentation]] and [[example code here |Poplar example code]]
  - Various common functions for data preparation, mainly used by other trees (e.g. time zone conversion, reading/writing)
- **Sycamore**: [[documentation here | Sycamore documentation]]  
  - Survey data summary statistics and preprocessed data
  - input: survey_timings data
  - Current maintainer: Zachary Clement

# Expected input data <a name="eip"/>

Explain how typical Beiwe data looks (study > participant > data_stream; sensors in on and off cycles, etc.). Mention that the methods are potentially useful for data generated differently too, but that that may require changes to the code.

Did you know you can use Python to download Beiwe data even more conveniently than from the portal? Download mano and follow these instructions here: https://github.com/harvard-nrg/mano

# Output & available summary statistics <a name="oas"/>

## GPS <a name="gps"/>
The outputs of the GPS module contains:  
(1) summary statistics for all specified participants (.csv);   
(2) imputed trajectories (.csv) in terms of timestamp, latitude and longitude. By default, it is set to FALSE;   
(3) all_BV_set (.pkl), which is a dictionary, with the key as the user ID and the value as a numpy array, where each column represents [start_timestamp, start_latitude, start_longitude, end_timestamp, end_latitude, end_longitude]. If it is your first time run the code, it is set to NULL by default. If you want to continue your analysis from here in the future, all_BV_set is expected to be an input in your new analysis and it will be updated in that run. The size of the file should be fixed overtime;   
(4) all_memory_dict (.pkl), which is also a dictionary, with the key as user ID and the value as a numpy array of other parameters for the user. If it is your first time run the code, it is set to NULL by default. If you want to continue your analysis from here in the future, all_memory_dict is expected to be an input in your new analysis and it will be updated in that run. The size of the file should be fixed overtime.   


### List of summary statistics

The summary statistics that are generated are listed below:

|     Variable                                  |     Type     |     Description of Variable                                                                                                                                                                                                                |     Description of What it Measures |
|-----------------------------------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      
|     obs_duration                                 |     Float    |     The total time when the GPS is on                                                                                                                                                                                   |     This variable quantifies the missingness and the uncertainty in all other estimates.| 
|     obs_day                                 |     Float    |     The total time when the GPS is on from 8AM to 8PM                                                                                                                                                                                |     This variable quantifies the missingness in daytime and the majority of uncertainty in all other estimates.| 
|     obs_night                              |     Float    |     The total time when the GPS is on from 8PM to 8AM                                                                                                                                                                                 |     This variable quantifies the missingness at night and the minority of uncertainty in all other estimates since the user is most likely at home.| 
|     home_time                                 |     Float    |     Time spent at home over the course of a day (in hours). | Note that a person can have non-zero `Distance traveled` when at home, which would indicate they are moving within their home. When `Home time` is zero, this indicates the person has spent the day away from home.|                                                                                                                                                                                    |     “Home” is the most frequently visited significant location for a person between the hours of 8pm and 8am each day over the course of follow up.|                                                                                                                                                                                                                                                                             
|     dist_traveled                             |     Float    |     Total distance travelled over the course of a day (in km)                                                                                                                                                                                 |     The sum of lengths of all flights. A flight is defined to be a longest straight-line trip of a particle from one location to another without a directional change or pause. Please find the technical details [here](https://github.com/onnela-lab/forest/wiki/Jasmine-documentation#other-technical-details). |                                                                                                                                                                                                                                                                                                                                                                                                                               
|     radius                        |     Float       |     Average radius that a person travels from their center   over the course of a day (in km)                                                                                                                                                  |     Centroid = the average of each ‘place visited’ (see   definition ‘significant location’) over the course of a day, with weights   proportional to the amount of time spent in the location.      The radius of gyration is calculated using a time-weighted   average of the distance between each place and the centroid, where weights   are measured in the same way. |   
|    diameter                          |   Float           |     Largest distance between any two places that a person visited in a day (in km) | Please find the technical details on how a place is defined [here.](https://github.com/onnela-lab/forest/wiki/Jasmine-documentation#other-technical-details) |                                                                                                                                                                                                                                                                                                                                                                                                                                        
|     max_dist_home                |    Float          |     Largest distance between any places that a person visited in a day and their home (in km)  |      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                
|     num_sig_places           |      int        |     Number of significant visited at any point over the course of a day                                                                                                                                                            |     Significant locations are distinct pauses which are at least 15 minutes long and 50 meters apart. They are determined using K-means clustering on locations that a patient visits over the course of follow up. Set K=K+1 and repeat clustering until two significant locations are within 100 meters of one another. Then use the results from the previous step (K-1) as the total number of significant locations. | 
|     av_flight_length                     |     Float         |     Average of the length of all flights (straight line movement) that took place over the course of a day (in km)                                                                                                                           |     GPS is converted into a sequence of flights (straight line movement) and pauses (time spent stationary).  A flight is defined to be a longest straight-line trip of a particle from one location to another without a directional change or pause. Note that a long flight could be composed of several short flights with different directions, but when calculating the average, it is the mean of those short flights. Please find the technical details [here](https://github.com/onnela-lab/forest/wiki/Jasmine-documentation#other-technical-details).|                                                                                                                                                                                                                           
|     sd_flight_length       |    Float          |     Standard deviation of the length of all flights (straight line movement) that took place over the course of a day (in km)                                                                                                                |     GPS is converted into a sequence of flights (straight line movement) and pauses (time spent stationary). The standard deviation of  flights of the day is reported. |                                                                                                                                                                                                                                                          
|     av_pause_duration                  |       Float       |     Average of the duration of all pauses that took place over the course of a day (in hour)   | We consider that a participant has a pause if the distance that he has moved during a 30-s period is less than `r` m. By default, `r`=10.|                                                                                                                                                                                                                                                     
|     sd_pause_duration      |    Float          |     Standard deviation of the duration of all pauses that took place over the course of a day (in hour) |     GPS is converted into a sequence of flights (straight line movement) and pauses (time spent stationary). The standard deviation of duration of pauses over the course of a day is reported. |                                                                                                                                                                                                            
|     entropy              |      Float        |     Entropy measure based on the proportion of time spent at significant locations over the course of a day |     Letting p_i be the proportion of the day spent at significant location I, significant location entropy is calculated as   -\sum_{i} p_i*log(p_i), where the sum occurs over all non-zero p_i for that day. | 
|     mis_duration               |      Float        |     Number of hours of GPS data missing over the course of a day | |                                                                                                                                                                                                                                                                                                                                                                                                                                 
|     Physical circadian rhythm                 |         Not Available     |     A continuous measurement of routine in the interval [0,1] that scores a day with 0 if there was a complete break from routine and 1 if the person followed the exact same routine as have in every other day of follow up |     For a detailed description of how this measure is calculated, see Canzian and Musolesi's 2015 paper in the Proceedings of the 2015 ACM International Joint Conference on Pervasive and Ubiquitous Computing, titled "Trajectories of depression: unobtrusive monitoring of   depressive states by means of smartphone mobility traces analysis."   Their procedure was followed using 30-min increments as a bin size.|
|     Physical circadian rhythm stratified      |     Not Available         |     A continuous measurement of routine in the interval [0,1] that scores a day with 0 if there was a complete break from routine and 1 if the person followed the exact same routine as have in every other day of follow up    |  Calculated in the same way as Physical circadian rhythm, except the procedure is repeated separately for weekends and weekdays. |

## Call & text logs <a name="ctl"/>
### List of summary statistics <a name="summary_tbl">


|     Variable                          	|     Type     	|     Description of Variable                                                                                 	|
|---------------------------------------	|--------------	|-------------------------------------------------------------------------------------------------------------	|
|     num_in_call                     	|       int       	|     The total number of incoming calls.                                                |
|     num_out_call                	|       int       	|     The total number of outgoing calls.                                  	|
|     num_mis_call                            	|       int       	|     The total number of missed calls.                                                     	|
|     num_in_caller                      	|        int      	|     The total number of unique individuals who called the subject.                                      	|
|     num_out_caller                 	|        int      	|             The total number of unique individuals called by the subject.                                              	|
|     num_mis_caller               	|      int        	|     The total number of unique individuals who called the subject but without answering.     	|
|     total_mins_in_calls          	|       float       	|     The duration (minute) of all incoming calls.                                         	|
|     total_mins_out_call          	|        float      	|     The duration (minute) of all outgoing calls.                                           	|
|     num_s      	|        int      	|     The total number of sent SMS.                                   	|
|     num_r                   	|      int        	|     The total number of received SMS.                                              	|
|     num_mms_s          	|       int       	|     The total number of sent MMS.                                                      	|
|     num_mms_r    	|        int      	|     The total number of received MMS.                                     	|
|     num_s_tel                    	|      int        	|     The total number of unique phone numbers that sent messages to the subject.                                               	|
|     num_r_tel                  	|      int        	|     The total number of unique phone numbers that received messages from the subject.     	|
|     total_char_s               	|        int      	|     The total number of characters in all sent messages.                                    |
|     total_char_r   	|        int      	|     The total number of characters in all received messages.                                      	|
|     text_reciprocity_incoming   	|        int      	|     The total number of unique phone numbers that sent messages to the subject but didn't get replied.                                     	|
|     text_reciprocity_outgoing  	|        int      	|     The total number of unique phone numbers that received messages from the subject but didn't reply.                                     	|
## Surveys <a name="sur"/>


The following variables are created in the "submits_and_deliveries_summary.csv" file. This file will only be generated if the config file and intervention timings file are provided.

|     Variable                          	|     Type     	|     Description of Variable                                                                                 	|
|---------------------------------------	|--------------	|-------------------------------------------------------------------------------------------------------------	|
|     survey id                    	|       str     	|     ID of the survey.   
|     num_surveys                    	|       str     	|     Number of surveys scheduled for delivery to the individual during the period.  
|     num_complete_surveys                    	|       str     	|     Number of completed surveys scheduled for delivery to the individual during the period.  
|     avg_time_to_submit                    	|       str     	|     Average time between survey delivery and survey submission.             


The following variables are created in the "submits_and_deliveries.csv" file. This file will only be generated if the config file and intervention timings file are provided.

|     Variable                          	|     Type     	|     Description of Variable                                                                                 	|
|---------------------------------------	|--------------	|-------------------------------------------------------------------------------------------------------------	|
|     survey id                    	|       str     	|     ID of the survey.   
|     delivery_time                    	|       str     	|     A scheduled delivery time.
|     submit_flg                    	|       int     	|     A "submission flag" which distinguishes submissions that are done by the same individual on the same survey.
|     submit_time                    	|       str     	|     Either the time when the user hit submit or the time when the individual stopped interacting with the survey for that session.
|     time_to_submit                    	|       str     	|     Time between survey delivery and survey submission.             


The following variables are created in a csv file for each survey.

|     Variable                          	|     Type     	|     Description of Variable                                                                                 	|
|---------------------------------------	|--------------	|-------------------------------------------------------------------------------------------------------------	|
|     start_time                    	|       str     	|     Time this survey submission was started.        
|     end_time                    	|       str     	|     Time this survey submission was ended.        
|     survey_duration                    	|       str     	|     Difference between start and end time. 
|     question_1, question_2, ...                    	|       str     	|     Responses to each question in the survey.  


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