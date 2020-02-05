# General template issues

**Generic possible issues**

There are certain issues that can arise that are common to many of the app templates. Please check [here](https://github.com/OfficeDev/microsoft-teams-stickers-app/wiki/Troubleshooting) for reference to these.

### **Problems while setting up the bot**

**1. Bot returns 'You're not authorized to access this bot. Please contact your administrator for help.'**

**Fix**		
- Please verify the account you are using to sign in to Microsoft Teams is of same tenant in which the bot is deployed. 
- Check whether tenant ID mentioned in application settings section of configuration menu for bot app service matches Microsoft Teams account tenant. Use the documentation provided [here](https://docs.microsoft.com/en-us/azure/app-service/configure-common) for reference
![Checking application settings in app service](https://docs.microsoft.com/en-us/azure/app-service/media/configure-common/open-ui.png)

**2. Cannot search for rooms through bot after deployment**

**Fix**	

After deployment, sync service will query rooms from Microsoft Exchange and insert into table storage. If the room count in Microsoft Exchange is large, then the sync operation will take a few minutes to complete the operation. Hence confirm if  the Azure Function has completed the sync operation and then retry to search for rooms from the bot. Follow the steps outline below:

 - Login to your Azure portal [link](https://portal.azure.com/)
 - Search for Function App in search bar
 - Select Function app created for Book-a-room bot
 - Under 'Functions', expand 'ExchangeSyncFunction' and click on 'Monitor' 

[[/Images/AzureFunctionApp.png|Function app in Azure portal]]
Here you can see whether app has successfully finished execution.

**3. Meeting requests are rejected even though room status is available**

**Fix**
-	This edge case scenario might occur due to IP blacklisting from the resource (room). In this case, room rejects all the meeting requests even though meeting gets created successfully
-	If you log in to Outlook using room credentials, email with following error will be there:
*Error: Remote Server returned '550 5.7.708 Service unavailable. Access denied, traffic not accepted from this IP.*
	 - To resolve this issue, you can remove IP from Office365 blocked IP list. To do so follow steps mentioned in this [link](https://docs.microsoft.com/en-in/microsoft-365/security/office-365-security/use-the-delist-portal-to-remove-yourself-from-the-office-365-blocked-senders-lis).
	 - If you are unable to remove IP, you can reach out to support by following steps mentioned in this [link](https://docs.microsoft.com/en-in/office365/admin/contact-support-for-business-products?view=o365-worldwide&tabs=online).


### **Problems while deploying to Azure**
**1. Error when attempting to reuse a Microsoft Azure Active Directory application ID for the bot registration**

Bot is not valid. Errors: MsaAppId is already in use. Creating the resource of type Microsoft.BotService/botServices failed with status "BadRequest"

This happens when the Microsoft Azure application ID entered during the setup of the deployment has already been used and registered for a bot.

**Fix**

Either register a new Microsoft Azure Active Directory application or delete the bot registration that is currently using the attempted Microsoft Azure application ID.

### **Problems while customizing bot**
**1. Client app packages restoration failure for first build**

Once repository is cloned and you try to build the solution in Visual Studio, build fails due to multiple NPM packages fails to install.

**Fix**

If you have cloned using Visual Studio, please retry to build solution after restarting Visual Studio.
If you still get errors, navigate to 'ClientApp' folder in project directory using file explorer. Open command prompt at this location and type 'npm install'. This will install app the packages for client app. Once it is done, try rebuild solution from Visual Studio.

**Didn't find your problem here?**

Please, report the issue [here](https://github.com/OfficeDev/microsoft-teams-apps-bookaroom/issues/new)