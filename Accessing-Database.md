The project uses a postgreSQL database to store sensor data. We sometimes want to access the database through various means to backup the database or edit values. To do this, you will need to have the command line tools for OpenShift (CloudApps) installed on your computer: https://uncch.service-now.com/sp?id=kb_article&sysparm_article=KB0011218

# Port Forwarding
Use a powershell terminal in vscode to run the following code.

`oc login -u YOUR_USERNAME api.cloudapps.unc.edu:6443`

Enter your password and press `enter`. Next copy, paste, and press enter to run the following code in the terminal:

`oc port-forward POD_NAME 9997:5432`

# pgAdmin4

# R