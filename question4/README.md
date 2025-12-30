Question 4: 
1. System Uptime Verification
Command: uptime Explanation: I executed the standard uptime command to check the system's current running time and load averages. Since my environment uses BusyBox, I omitted the -p flag which is not supported.

2. User Process Listing
Command: ps Explanation: I used the ps utility to generate a snapshot of all active processes currently running within my user session.

3. CPU Usage Analysis
Command: top -n 1 Explanation: I ran the top command for a single iteration to identify which tasks are currently consuming the most CPU resources.

4. Background Process Execution
Command: sleep 500 & Explanation: I demonstrated how to initiate a background process using the ampersand (&) operator, allowing me to continue using the terminal for other tasks.

5. Process Priority Management
Command: nice -n 10 sleep 100 & Explanation: I adjusted the "niceness" of a background process to lower its priority, ensuring it does not compete heavily for resources against critical system tasks.

6. Memory Usage Monitoring
Command: free Explanation: I utilized the free command to check the system's memory allocation, providing a summary of used and available RAM.

7. Disk Space Inspection
Command: df -h . Explanation: I checked the available disk space for the current partition to ensure there is enough storage capacity for my files.

8. Shell Identification
Command: echo $SHELL Explanation: I retrieved the value of the $SHELL environment variable to confirm which command interpreter is currently active.

9. Output Redirection
Command: uname -a > system_report.txt Explanation: I practiced output redirection by saving the detailed system kernel information into a permanent text file named system_report.txt.

10. Disk Usage Visualization
Command: du -h -d 1 ~ Explanation: I used the disk usage utility with a depth limit of 1 to visualize the size of each main folder in my home directory.