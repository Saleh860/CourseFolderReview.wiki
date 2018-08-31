Welcome to the CourseFolderReview wiki!

# Overview of the Review Process

The Review Cycle starts when a new file is submitted using the Course File Submission Form.  All course file sections can be uploaded using the Form.

When a file is submitted, it automatically appears on the Review Web App. The Web App allows reviewers to view submitted files and mark files either as approved (OK) or in need for modification (NO). Review decisions are automatically processed every hour and a notification email will be sent to the submitter of the file. 

The reviewer can also have more control over the review process throw a Review Sheet. A course folder section can be marked as “N/A” to signal that the section is not required for this specific course.

When a reviewer marks a reviewed file as “Approved”, it will automatically be moved to the corresponding Course Folder and a notification email will be sent to the file submitter. The file’s final status will be “Completed”.

When a reviewer marks a file as “Send Comments”, a notification email will automatically be sent to notify the submitter of the file to respond to the comments within, and the file is marked as “Awaiting Response”. To update the uploaded file, the submitter simply uploads the new file again using the Course File Submission Form. 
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

# Configuration

# Documentation