# Prerequisites
To begin, you will need to have the UPN setup under configuration in Azure App service.
![ConfigurationScreenUPN](https://github.com/OfficeDev/Kronos-Workforce-Central-Bot/wiki/Images/ConfigurationScreenUPN.jpg)

Update the UPN field by clicking on it and provide the emailid value with which you want to login to the Configuration app. Save App settings.
# Step 1: Access the Configurator App
1. Go to the configuration app, which is at `https://[BaseResourceName]-config.azurewebsites.net`. [BaseResourceName] is provided during App deployment.
2. Log in to the configuration app using the UPN provided in the UPN field under configuration settings as explained in the prerequisites section.
3. If there is an issue in login, make sure the UPN email id provided is in the same tenant which is provided under Tenant field under configuration settings
![ConfigurationScreenTenant](https://github.com/OfficeDev/Kronos-Workforce-Central-Bot/wiki/Images/ConfigurationScreenTenant.jpg)
4. Click on the Edit button shown on the top right to enter/edit values.
# Step 2: Provide the values under Tenant configuration
1. Provide the below values under the Tenant configuration section.
	1. Tenant Id: MS Teams instance tenant id.
	2. Kronos endpoint URL: The endpoint URL of Kronos.
![ConfigurationAppTenant](https://github.com/OfficeDev/Kronos-Workforce-Central-Bot/wiki/Images/ConfigurationAppTenant.jpg)

NOTE: These are mandatory fields.
# Step 3: Provide the values under Kronos Superuser configuration
1. Provide the below values under Kronos Superuser configuration section.
	1. Username: User name of the Kronos Superuser.
	2. Password: Password of the Kronos Superuser.
![ConfigurationAppSuperUser](https://github.com/OfficeDev/Kronos-Workforce-Central-Bot/wiki/Images/ConfigurationAppSuperUser.jpg)

NOTE: These are mandatory fields.
# Step 4: Provide the values under Paycode configuration
1. Please select the paycode type to be mapped to paycode name.
2. Provide paycode name to be mapped to the paycode type. The paycode name needs to be available in the Kronos. The provided paycode name will be validated in the "Kronos endpoint URL" provided under "Tenant configuration" and using Superuser values provided under "Kronos Superuser configuration". If the values are not provided in the section or if the paycode name is not available in Kronos a corresponding error message will be shown.
![ConfigurationAppPaycode](https://github.com/OfficeDev/Kronos-Workforce-Central-Bot/wiki/Images/ConfigurationAppPaycode.jpg)
3. Click on Add to add to the table shown on the right side.
4. Click on Submit button.