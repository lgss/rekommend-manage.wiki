## Opening project in local development environment (windows)
* open visual studio code
* click `file` on the toolbar
* click `open folder` on the revealed drop down
* navigate to the project folder in the pop up file explorer
* click on the project folder
* click `select folder` on the pop up file explorer

## Running project locally
* Add `.env` file to your project and set the following variables;
```
VUE_APP_S3D_BUCKET = bucket_name_here
VUE_APP_API_ENDPOINT = endpoint_here
```
* click `terminal` on the toolbar
* click `new terminal` on the revealed drop down
* In the terminal window type `npm run serve`
