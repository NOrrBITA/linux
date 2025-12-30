Question 1: Environment Verification
1. User Identity Verification
Command 1: whoami Explanation: I ran this command to confirm exactly which user account I am currently logged into on the IxD Systems lab machine.

Command 2: groups Explanation: This allowed me to verify the security groups my account belongs to, ensuring I have the necessary permissions for this lab.

2. Workspace Validation
Command 1: pwd Explanation: I used this to print the absolute path of my current working directory to make sure I was in the correct workspace.

Command 2: ls -l Explanation: I executed a long-format list to see the details of all files and directories, including permissions and timestamps.

3. Environment Confirmation File
Command: echo "Linux user environment verified" > user_info.txt Explanation: I used the echo command to generate the required text and used the > operator to save it into a new file called user_info.txt.

4. File Integrity Check
Command: wc -c user_info.txt Explanation: I used the word count utility with the -c flag to display the exact character count of my newly created verification file.

5. Learning the Tools
Command: mkdir --help Explanation: Since the man system was unavailable, I accessed the help documentation to find the -p option for creating parent directories.

6. Home Directory Inspection
Command: ls ~ | sort Explanation: I listed the home directory contents and used a pipe to sort the output alphabetically for better readability.

7. Log Investigation
Command: grep "admin" log.txt Explanation: I used the grep command to search through the log.txt file and pull out only the lines containing the keyword "admin".

8. System Information Check
Command: uname -r Explanation: This command allowed me to check the specific kernel release version currently running on this Linux environment.

9. Network Connectivity Test
Command: ping -c 4 www.google.com Explanation: I sent four ICMP request packets to Google's server to confirm that my lab machine has active internet connectivity.

10. System Health Awareness

Command: uptime Explanation: I checked the system's "uptime" to see how long it has been running and to observe the current system load averages.
