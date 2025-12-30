Question 2: File and Directory Management
1. Project Workspace Setup
Command: mkdir documents Explanation: I created a new directory named documents in my home directory to act as a dedicated workspace for all project-related files.

2. File Creation
Command: cd documents && touch plan.txt Explanation: I navigated into the newly created documents folder and initialized a blank text file named plan.txt using the touch command.

3. Content Addition
Command: echo "This is the primary project plan for IxD Systems." > plan.txt Explanation: I used the echo utility and the redirection operator to add a specific project note into the plan.txt file.

4. File Metadata Verification
Command: ls -l plan.txt Explanation: I performed a long-format listing to verify the file's metadata, ensuring the permissions are correct and that my username is listed as the owner.

5. File Duplication
Command: cp plan.txt plan_copy.txt Explanation: I created an exact duplicate of the project plan, naming it plan_copy.txt, to demonstrate the ability to clone files within the filesystem.

6. Directory Renaming
Command: cd .. && mv documents project_documents Explanation: I moved back to the parent directory and used the mv command to rename the documents folder to project_documents for better organizational clarity.

7. Archival Structure
Command: mkdir project_documents/archive Explanation: Inside the renamed directory, I created a sub-folder named archive to store older versions or copies of project files.

8. File Organization
Command: mv project_documents/plan_copy.txt project_documents/archive/ Explanation: I used the mv command to transfer the duplicated plan file into the archive subdirectory, keeping the main workspace clean.

9. Recursive Listing
Command: ls -R project_documents Explanation: I ran a recursive list command to display the entire directory structure, confirming that all files and subdirectories are correctly placed.

10. Path Verification
Command: readlink -f project_documents/archive/plan_copy.txt Explanation: I used the readlink utility with the -f flag to find and display the full absolute path of the archived file.