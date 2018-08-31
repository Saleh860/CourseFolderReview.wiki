# Installation Instructions
1. Create a new folder to install the Course Folder Review Process

2. Make a copy of the [Course Folder Review Process](https://docs.google.com/spreadsheets/d/1otQdGC4PG3XEXl-iFDGiWz17b16K6m5kULJQhGHzrMc/edit?usp=sharing) spreadsheet file into the installation folder and edit its contents to reflect your needs. 

3. Edit the script embedded in the spreadsheet (From menu: Tools -> Script Editor)

4. In the Install.gs script, insert the new Configuration spreadsheet file Id in the variable "configurationFileId". 
You can obtain a file Id from the browser Url: https://docs.google.com/spreadsheets/d/{the_id_will_be_here}/edit#gid=0

5. Publish (Deploy as Web App) and take note of the web app URL for future references. Select

   a. Execute the app as: User accessing the web app

   b. Who has access to the app: Anyone

6. Run the "install" function once. When asked, authorize the script as needed

7. Give all users read-only access to the installation folder

8. Give reviewers edit access to the following files:

   a. Review Sheet

   b. Course Folder Review Process Log

9. Open the automatically generated Course Folder Submission Form" and when prompted, Restore the missing upload folder.

10. You may share the web app URL with all users. It will show special review buttons (OK, No) only to authorized reviewers who have edit access to "Review Sheet". It will show shortcut links to the Course Folder Submission Form
review buttons (OK, No) only to authorized reviewers who have

Now, you should be all set!