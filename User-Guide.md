**NOTE:** The instructions in this user guide was originally written for version 1.6 of the Pipeline 2 Web UI, and might need some adjustments in some places.

## First Use

The first time that you use the Web UI, you will be asked to create an administrative account. You are able to create additional administrators later. This administrator will be named "Administrator", but you can change the name later as well.

For the Web UI to be able to communicate with the Pipeline 2 Engine, you must tell it where to find the Web API endpoint of the Pipeline 2 Engine. A common configuration is to run the Web API endpoint on the same computer as the Web UI, on port 8181 or 8182. If this is the case, a message will appear saying that a Pipeline 2 Engine is running at one of those addresses, and a button to choose that address.

If the Pipeline 2 Engine at the given Web API endpoint requires authentication, you will be required to provide the authentication ID and the secret text.

When the administrator account and the Web API is configured, a welcome message will appear, and you are ready to start using the Pipeline 2 Web UI.

## Create Job

Clicking the "Get Started" button on the welcome screen, or the "Create Job" item in the top navigation bar, will take you to the page where you create jobs. You can start either uploading the files you want to process, or choose the script you want to run.

In most modern browsers you can drag-and-drop files. ZIP-files are treated as directories. If you want to upload a directory structure, the files has to be zipped.

A progressbar will be displayed for each file that is uploading, along with the filename, filesize and a cancel button to cancel the upload. The overall progress of all uploads together are displayed above the list of uploads. When uploads finish, the Web UI will try to determine what kind of fileset has been uploaded and display it right under the "Files" headline.

In the "Scripts" panel, a table listing all the scripts along with a description of each script are listed. Select a script by clicking its name.

After selecting a script and (optionally) uploading files, you fill out the scripts parameters in the "Options" panel. Optional parameters are by default hidden; click the "Show"-link to show the optional parameters. When you're done configuring the job, click "Start job" to start the job.

## Job View

When you start a job you are automatically redirected to the job view page. You can also access this page through the "Jobs" menu item in the navigation bar at the top of the page. The job view page shows you the state of the job, job details like which script it runs and when it was started, the execution log as well as access to a detailed log.

The Pipeline 2 Engine will by default run at most two jobs at the same time. If you create more jobs, those jobs will be queued.

When a job completes without errors, a download link will appear which lets you download the results.

When a job fails, you may check the execution log for more information about why it failed.

Jobs will output log statements to indicate their execution progress. The list of messages will appear in the execution log at the bottom of the page. The most recent message will also appear right below the job state.

A link is also provided to a more detailed log. The detailed log is a text file with more technical information. If you encounter a problem while executing job and want to ask for help (for instance on the DAISY Pipeline 2 forum), you should attach the detailed log.

## Jobs List

By clicking the "Jobs" item in the top navigation menu you will be presented with a list of jobs. Normal users will see only their own jobs, while administrators can see everyones jobs. An icon in the first column indicates the state of the job (queued, running, failed, success). The second column gives the job name.

## About Page

The about page contains a description of what DAISY Pipeline 2 is as well as external links to where you can find more information and get support. At the bottom, the version of the Pipeline 2 Engine and the Web UI are stated.

## Admin Settings (for administrators)

Administrators have access to the "Admin settings" page, where they can configure several aspects of the Web UI; Users and Permissions, the Pipeline 2 Web API, Upload directory, E-mail settings, Maintenance, and Appearance.

For more info, see the [Administrator settings] page.

### Users and Permissions

The "Users and Permissions" tab lets you configure who gets access to the Web UI. The "General settings" contains two items; "Authentication" and "Show optional parameters". If you find that you need to use optional parameters of a script a lot (when creating jobs) then it might be a good idea to enable the "Show optional parameters" option so that you don't have to expand them all the time. The "Authentication" option has three modes; Public, Guest and Authenticated. In authenticated mode, only users with a username and password can log in. In guest mode, users will be presented with the login page, but has the option of logging in as a guest. In public mode, users are automatically logged in as a public user.

#### Authenticated Mode

The "Add user" panel lets you create a user. Users are uniquely identified by their e-mail address.

If e-mails are enabled you don't have to provide a password.

When e-mails are enabled, the user that was created will receive an e-mail with a link to where they can activate their account.

By clicking the link in the e-mail, the user will be presented with a form where they can set their password.

The name of the user that was created will appear in the list of users on the left side of the "Users and permissions" tab in "Admin settings". You can change the details of the user here, as well as re-send the activation e-mail in case the user didn't get the previous e-mail. If the user has forgot their password, the admin can send a "forgotten password" e-mail from here as well.

Normal users can only see their own jobs and cannot access other jobs than their own.

Users can change their own account details from account page, which is available by clicking their own name right next to the "Log out" menu item in the top navigation bar.

If e-mail is enabled, users can click a button on the login page to get a new password.

By clicking the button to get a new password you will get an e-mail with a link to a page where you can choose a new password.

#### Guest Mode

In addition to authenticated users, guests without a username can also use the Web UI if the Web UI is running in guest mode. Guest mode is useful if you want to let users try the Web UI before aquiring an account. However, there is currently not any way to restrict which scripts guests gets access to or how big files they are allowed to upload, so the usefulness of guest mode is limited in this version of the Web UI.

By clicking the name of the guest in the list of users under the "Users and permissions" tab in the "Admin settings", you can change the name of the guest user to something else.

In guest mode, there will be a button on the login page that lets you log in as a guest.

When logged in as a guest, and if e-mails are enabled, there will be an extra script parameter at the bottom of the "Options" panel on the "Create Job" page. If you fill in your e-mail address here, you will get an e-mail with a link to the job you create so that you can access the job later.

The e-mail contains a link to the job you just created. In guest mode there is no jobs list. Guests cannot access eachothers jobs. So if you close the browser window with the job details, there is no way to find the job through the Web UI. The only way to get back to the job is to follow the link in the e-mail.

#### Public Mode

In public mode, everyone is automatically logged in as a public user and redirected to the "Create Job" page. Public mode is useful if the Web UI is installed behind a firewall for use inside an organization, where having to log in can be just an annoyance that serves no purpose.

All public users have access to the jobs created by other public users.

### Pipeline 2 Web API

Under the "Pipeline 2 Web API" tab you can configure the Pipeline 2 Web API endpoint just like you could during the First Use setup wizard. Enter the address, authentication ID and secret token of the Pipeline 2 Engine you want to connect to.

### Upload Directory

The upload directory can be configured under the "Storage directories" tab in the same way that it was configured during the First Use setup wizard.

### E-mail Settings

If you enable e-mails then users can retrieve lost passwords, and guest users can get a link to their jobs.

If you have a GMail account you can simply enter your username and password in the GMail panel.

You can configure any other SMTP server manually in the "SMTP" panel.

### Maintenance

In the "Maintenance" tab you can set up automatic deletion of jobs after a certian duration.

### Appearance

Under "Appearance" you may change the title and visual theme of the Web UI. The title is what appears to the left in the top navigation bar, and as the tab or window title in the browser. Visual themes change the colors and fonts of the Web UI. Themes from the open source project Bootswatch are included as a demonstration. More information on how to create your own themes can be found in the Web UI Branding guide.
