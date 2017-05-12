# Capturing basics from device  

- want to capture the timestamp when the capture was performed   
- want to capture the hostname of the device  
- possibly capture the command string.

## Timestamp  
When the SI4093 when the plink script logs in, the cli dumps some general switch info;

```
IBM Flex System Fabric SI4093 System Interconnect Module.

System Information at 10:03:31 Tue May  9, 2017
Time zone: America/US/Eastern
Daylight Savings Time Status: Enabled

IBM Flex System Fabric SI4093 System Interconnect Module
```
From this dump, we should be able to grab the timestamp when the script logged in.

## Hostname  

- We should be able to grab the hostname from the cli prompt.  

`switch>en`   

or  

`switch#`  
