### LoadRunner section
LRpath=C:\Program Files (x86)\HP\LoadRunner\bin\wlrun.exe (path to LoadRunner controller executable to be run with command line options)  
TimeoutDefault=90 (timeout periode in minutes in which testruns should be finished otherwise the assumption is that something went wrong with LoadRunner)  

### Graphite section
GraphiteHost=x.x.x.x (Graphite IP address or host name)  
GraphitePort=2003 (Graphite port number)  

### Targets-io section
Host=x.x.x.x (Targets-io IP address or host name)  
Port=80/443 (Targets-io port number)  
UseSSL=1 (Use SSL? default is 1: yes)  
UserProxy=0 (Use default configured proxy? default is 0: no)  
ProductName=LOADRUNNER (existing product in Targets-io)  
DashboardName=LOAD (existing dashboard in above specified product)  
ProductRelease=1.0 (release number to be used to group testruns)  
RampUpPeriod=10 (value in minutes used for benchmarking: rampup period specified will be left out benchmark calculations)   

### LR2Graphite section
TimeZoneOffset=-1 (optional parameter to correct timezone differences between LoadRunner and Graphite timestamps)