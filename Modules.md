# Intro
Modules are expansions to Vynae's functions, managed through external scripts that are called as needed. These extra functions aren't necessary to Vynae's essential functions and do not need to be used or downloaded for Vynae to work. Modules can be run stand-alone or launched using Vynae -Module.

# Modules 
## Integrity Check
The Integrity Check module adds the ability to create a scheduled task that repeatedly runs every x minutes. This task creates a control list the first time it is run, containing all currently running processes. When the task is triggered, the module then runs in task mode and compares the control list to the current list of processes running, displaying those processes that do not match both lists. 

Integrity Check only supports PowerShell 7+ as it uses Out-GridView to display results. 

## TBA Version detection and Updater
Module to detect the current version of PowerShell and upgrade to the most recent version. 

## TBA Registry analysis
Module that runs through registry keys looking for anomalies.

## TBA Network Monitor 
Firewall and net connection analysis.