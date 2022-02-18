#### Deployment type
Cloud

Production 
------

**Step 1:** Navigate to this folder in AWS `evercheck-releasing-packages` 
 - Copy all the files in this folder:
 (Bukect) `**evercheck-releasing-packages\Production\09-21-2021\Licenses\EmployeeUploadFTP**`

**Step 2:** In the machines where the ProcessCustomFile process is running.
- Navigate to this folder: **/ceb_applications/Evercheck/EmployeeUploadFTP/**
- Backup the current files.
- Paste and replace all the files copied in **step 1**


Demo
--
**Step 1:** Navigate to this folder in AWS `evercheck-releasing-packages` 
 - Copy all the files in this folder:
 (Bucket) `**evercheck-releasing-packages\Demo\09-21-2021\Licenses\EmployeeUploadFTP**`

**Step 2:** In the machines where the ProcessCustomFile process is running.
- Navigate to this folder: **/ceb_applications/Evercheck/EmployeeUploadFTP/**
- Backup the current files.
- Paste and replace all the files copied in **step 1**



**NOTE** If something goes wrong, place the backup files back to the folder and remove the other ones.