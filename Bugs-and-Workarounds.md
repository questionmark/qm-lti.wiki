# Bugs and Workarounds

The following are known bugs / issues that were found in development, as well as ways to mitigate them:

* **Path connects to previous build**: Make sure IIS_IUSRS are allowed full control in C:/Windows/temp.
* **Invalid Nonce - http://lti.tools/test/tc-return.php?lti_errormsg=Sorry%2C+there+was+an+error+connecting+you+to+the+application.&lti_errorlog=Debug+error%3A+Invalid+nonce**: The nonce was already used; in order to fix this issue, click the 'Save data' button twice to reset the nonce.
* **Pre-defined Configurations: When entering localhost/LTI, the following error page appears: Sorry an error occurred; please try again.[Your configuration settings have been pre-defined.]**: Check config.php to verify that the single tenant configurations were not in place. If they are, remove them and multi-tenant configuration should be made available.
* **Pathing issue on local configuration of LTI Connector**: Remember to rename /LTI/ path in config.php when placing in localhost.
* **Can't save / modify changes in LTI Connector folder**: Change the permissions for full control on IUSR for the relevant folder and files.
* **Error 406 - Not Acceptable when creating Admin or Participant**: 406 is a generic error that is typically not related to the actual process in place. Many issues can result in this error, eg. Duplicate emails, invalid account details from previous entries, etc. 
* **Assessment completions aren't being saved**: Try reuploading the lti.pip file; there is a chance the file was not preserved.

