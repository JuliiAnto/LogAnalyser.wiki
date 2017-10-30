# Purpose of LogAnalyser tool 
Tool scans given directory for log files, filters log records that conforms and aggregate statistic according to input parameters. Filtered records are written in the given output file. Aggregated statistic (grouped files) are printed in the console.

# General statements
Each log file is a file with log extension. File contains certain number of records.     
Each record starts from new line and has next structure: `<log data>	<user name>	<message>`.  
The delimeter is tabulation symbol.
The format of log data is dd/MMM/YYYY.  
Example of log record:  
`25/Oct/2002:13:55:36	Ann	File was correctly opened`

# Input data
Input data consists of filter, grouping and tool parameters. Each parameter should be written as `-<parameter name>`. Parameters are separated using space symbol.
## Filter parameters
They are used to filtrate records.
* Username: `-usr <username>`
* Time period - start date-end date: `-timeP <start date-end date>`
* Pattern for custom message  - regular expression: `-pat <regex expression>`  
! At least one parameter should be specified.
## Grouping parameters
They are used to aggregate statistic   
* Username: `-grusr`  
* Time unit (e.g. 1 hour, 1 day, 1 month): `-grtime [hour/day/month/year]`  
! At least one parameter should be specified.
## Tool parameters 
* Path to directory with log files: `-pathI <path>`  
* Output file path - path to file where statistic should be written: `-pathO <path>`  
* Number of threads used to process files. Each file can be processed in separate thread. (default=1): `-thrN <threads number>`  
Paths preferred to be written in double quotes, should be legal path to file according to UNC. Number of threads should be integer positive.
# Output data
Output data is presented by a file with filtered records. Aggregated statistic - is a count of records grouped by grouping input parameters. It is printed in console in format: `[<Name>] <Date in increments of time unit> <count of records>`
`Grouping:`  
`name    year    count of records`    
`John    2001    12`  
`John    2000    12`  
`John    2002    34208`  
`Ann     2000    12`  
`Ann     2001    12`  
`Frank   2000    36`  
`Frank   2001    36`  
`Frank   2002    102624`  
`Ann     2002    34208`  

# How to use
! in order to launch application you need JRE 1.8 to be installed on machine.  
To launch application you need to execute jar file.  
For example via cmd:  
`java -jar loganalyzer-1.0.jar`    
When application is started you may type `-h` to see help about parameters. If you type string with correct parameters you will see result via console and filtered log in output file.  
Example of correct input:  
`-pathI "C://Users//DDD//IdeaProjects//LogAnalysator//logs" -usr Ann -pat Error(.)*  -grtime year -thrN 5 -pathO "C://Users/DDD/IdeaProjects/LogAnalysator/outbound.log"`  

