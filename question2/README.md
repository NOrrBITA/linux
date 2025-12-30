Question 2: File and Directory Management
1. Project Workspace Setup
Command: mkdir ~/documents Explanation: Acting as a junior administrator, I created a new directory called documents in my home folder to serve as the main repository for project-related files.

2 & 3. File Creation and Content Addition
Command: cd ~/documents && echo "This is a primary project plan for the IxD Systems environment." > plan.txt Explanation: I navigated into the new workspace and used the echo utility with the redirection operator (>) to simultaneously create plan.txt and populate it with the required project text.

4. File Metadata Verification
Command: ls -l plan.txt Explanation: I ran a long-format listing to audit the file's metadata, specifically verifying the permissions and confirming that my username is recorded as the owner.

5. File Duplication
Command: cp plan.txt plan_copy.txt Explanation: I used the cp command to generate an exact copy of the project plan, demonstrating the ability to clone files within the Linux filesystem.

6. Directory Renaming
Command: cd ~ && mv documents project_documents Explanation: I moved back to the home directory and renamed the documents folder to project_documents to better reflect its purpose within the project scope.

7. Archival Structure
Command: mkdir project_documents/archive Explanation: Inside the renamed directory, I created a sub-folder called archive to facilitate organized storage of secondary files.

8. File Organization
Command: mv project_documents/plan_copy.txt project_documents/archive/ Explanation: I used the mv command to transfer the duplicate file into the archive subdirectory, ensuring the primary workspace remains clean.

9. Recursive Listing
Command: ls -R project_documents Explanation: I executed a recursive list to display the full directory hierarchy and verify that all files and sub-folders are in their correct locations.

10. Path Verification
Command: readlink -f project_documents/archive/plan_copy.txt Explanation: I used the readlink utility to find the absolute path of the moved file, which provides a definitive confirmation of its place in the filesystem.
