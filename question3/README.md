Question 3:

1. File Creation
Command: echo "Testing disk and links" > sample_data.txt Explanation: I created a base text file to serve as the source for all subsequent link and disk operations.

2. Hard Link Creation
Command: ln sample_data.txt sample_hard.txt Explanation: I created a hard link which acts as an additional name for the same data on the disk.

3. Symbolic Link Creation
Command: ln -s sample_data.txt sample_soft.txt Explanation: I created a symbolic link (soft link) that acts as a shortcut or pointer to the original filename.

4. Inode Verification
Command: ls -i sample_data.txt sample_hard.txt sample_soft.txt Explanation: I checked the inode numbers to prove that the hard link shares the same index node as the source, while the soft link has its own.

5. Inode Analysis
Command: stat sample_data.txt Explanation: I analyzed the file stats to confirm the link count increased after creating the hard link, showing they share the same physical data.

6. File Metadata Inspection
Command: ls -l sample_data.txt Explanation: I used the long-format listing to inspect the file's metadata, including its size, ownership, and permissions.

7. Disk Usage Check
Command: du -sh ~ Explanation: I checked the total disk usage of my home directory in a human-readable format to monitor how much space my files are consuming.

8. File Size Overview
Command: ls -lh Explanation: I listed all files with the -h flag to see their individual sizes in KB or MB rather than just bytes.

9. Link Deletion Test
Command: rm sample_soft.txt && ls sample_data.txt Explanation: I deleted the soft link and verified the original file still exists, proving that removing a pointer does not delete the actual data.

10. Disk Utility Demonstration
Command: df -h Explanation: I ran the df command to display the overall disk space availability on the entire system's filesystems.