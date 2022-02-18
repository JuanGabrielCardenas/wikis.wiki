**EmployerExportFile**
- `1.` Navigate to this folder in AWS evercheck-releasing-packages Bucket: **evercheck-releasing-packages\Demo\08-30-2021\EmployerExportFile**
- `1.2.` Copy all the files in this folder.
- `2.` In the machines where the EmployerExportFile process is running, navigate to this folder: **/ceb_applications/Evercheck/EmployerExportFile**
- `2.1.` Backup the current files.
- `2.2.` Paste and replace all the files copied in **step 1.2**
- `3.` Add this new variable **<add key="IdMachine" value="1" />** in the file **Evercheck.Applications.EmployerExportFile.exe.config**
- **NOTE** If something goes wrong, place the backup files back to the folder and remove the other ones.
