# RTOS Ceiling-Priority Protocol (CPP) Scheduling
## Objective
Implement the Ceiling-Priority Protocol (CPP) based on the RM scheduler in uC/OS-II.
## Problem Definition
uC/OS-II uses a variation of the priority inheritance protocol to deal with priority inversions. In this assignment, we are going to implement the CPP based on the RM scheduler in uC/OS-II. The core logic ensures that whenever a task attempts to lock a resource, its priority is instantaneously raised to the predefined priority ceiling.
## example task set
### Periodic Task Set
| Task ID | Arrive Time | Execution Time | Task Period | Execution R1 Lock Time | Execution R1 Unlock Time | Execution R2 Lock Time | Execution R2 Unlock Time |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 2 | 6 | 15 | 1 | 4 | 2 | 5 |
| 2 | 0 | 7 | 20 | 5 | 6 | 1 | 3 |

### output format
| Tick | Event | CurrentTask ID | NextTask ID |Response Time | Blocking Time | Preemption Time | Resource Name |Priority Inheritance|
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |:---: |
| ## | Preemption | task(ID)(job number) | task(ID)(job number) |  |  |  |||
| ## | Completion | task(ID)(job number) | task(ID)(job number) | ## | ## | ## |||
| ## | MissDeadline | task(ID)(job number) | ---------- |  |  |  |||
| ## | LockResource | task(ID)(job number) |  |  |  |  |R#|## to ##|
| ## | UnLockResource | task(ID)(job number) |  |  |  |  |R#|## to ##|
### Event Description
1. Blocking Time: Time blocked by task which priority lower than itself.
2. Preemption Time: Time blocked by task which priority higher than itself.
## Result
### The results of Task Set 1:
![alt text](Result/image.png)
![alt text](Result/image-1.png)
### The results of Task Set 2:
![alt text](Result/image-2.png)
![alt text](Result/image-3.png)

## Flow Chart
![alt text](Result/uCOSII-CPP.jpg)

In accordance with the flowchart provided below, modifications were made to the kernel source code to implement the EDF scheduling algorithm.