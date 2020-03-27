## Continuous deployment to Azure app services

Continuous Deployment service in Azure app services offers merging latest code changes to Azure hosted environment from GitHub. It helps to seamlessly update the Azure services without need of new deployment.

Please follow below steps to deploy latest changes to the app service:

1. Log in to the Azure Portal for your subscription.

1. Select App Services from left menu blade

    [[https://github.com/OfficeDev/microsoft-teams-apps-bookaroom/wiki/Images/Azure-appservice-menu.png|Azure app service menu blade]]

1. Search and select the app service name (search for the `base resource name`) which is created during first deployment. For e.g. `constoso-faqplusv2`.azurewebsites.net

1. Select Deployment Center under menu blade

    [[https://github.com/OfficeDev/microsoft-teams-apps-bookaroom/wiki/Images/Deployment-center.png|Deployment center in Azure app service]]

1. Click on Sync to synchronize the latest bits from GitHub master branch

    [[https://github.com/OfficeDev/microsoft-teams-apps-bookaroom/wiki/Images/sync-github.png|Sync GitHub deployment]]

    _note_: please make sure that `Repository` name is pointing to correct OfficeDev repo.

1. Once the deployment is successful, please restart the app service and check the application is working.  