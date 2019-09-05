# Webviz application hosting on Azure

This guide show you step by step how to deploy and host a _Webviz application_ on Azure.

:construction: **Content is under construction and not verified for production**.

## 🐳 Create an application (with premade example content)

1) Go to https://portal.azure.com and log in.
1) Click on _**Create a resource**_.

    ![image](https://user-images.githubusercontent.com/31612826/64233928-87abbf80-cef5-11e9-9bcc-0e889a8c20be.png)

1) Select _**Web**_ and then _**Web App for Containers**_.

    ![image](https://user-images.githubusercontent.com/31612826/64234573-e7ef3100-cef6-11e9-8f15-29eb0df7991a.png)
    
1) Fill in the required settings under the _**Basic**_ tab.
     - **Subscription:** Select the resource subscription....
     - **Resource Group:** ...and the subsequent resource group you want the application cost to be allocated to.
     - **Name:** Choose your wanted application name (which also becomes the first part of the URL-address for the application). A ✔️ appears if the name you type is available.
     - **Publish:** Choose _**Docker image**_
     - **Operating system:** Choose _**Linux**_
     - **Region:** Choose an appropriate region. You usually want to choose a region physically close to the majority of the end users, but also, _**ensure that all data owners consent to the content of the application being stored on Azure in the chosen region**_, if applicable.
     - **Linux Plan**: Choose an appropriate cost/resource plan. For an overview of app service plans, see https://azure.microsoft.com/en-us/pricing/details/app-service/linux/. Simple applications with low traffic can e.g. choose one of the basic service plans (B1-B3).

1) Flip over from the _**Basic**_ tab to the _**Docker**_ tab. Choose the following settings:
    - **Options:** Single Container
    - **Image Source**: Docker Hub
    - **Access Type**: Public
    - **Image and tag**: webviz/example_image:latest

1) Flip over from the _**Docker**_ tab to the _**Review and create**_ tab. Review your settings and then click _**Create**_. The deployment of your initial example app will now begin (it can take a couple of minutes). When the page says _**Your deployment is complete**_ click on _**Go to resource**_. 

:tada::confetti_ball: _Your application is now deployed. You should be able to see the URL link to the application in the top right area in the resource overview (usually something like **https://(YOURAPPNAME).azurewebsites.net**). Go there and verify that the example Webviz application is running (it might take a couple of minutes the first time before it appears)._ :confetti_ball::tada:

## 📖 Add logging

It is useful to have a log available in case somethings go wrong. To enable application logging, click on **App Service Logs** in the left menu of the app resource overview:

![image](https://user-images.githubusercontent.com/31612826/64257989-b4c49600-cf26-11e9-9478-16ae8c41f750.png)

From there, select
  - **Application Logging**: File System
  - **Quote (MB)**: Default value or something you select.
  - **Rentention Period (Days)**: Number of days you want the log to be stored.

Click on **Save** and you have enabled application logging 📖 

## 🔑 Add authentication

Your application from the previous step is currently completely open. No authentication is necessary to browse the application. However, adding authentication is easy using built-in Azure functionality.

1)  From the app resource page (where you ended the previous task) click on _**Authentication / Authorization**_ and then select the values shown here:

    ![image](https://user-images.githubusercontent.com/31612826/64258480-9f9c3700-cf27-11e9-9a20-456a8ef3136c.png)

2) Then click on _Azure Active Directory: Not configured_. and choose the values shown below. Note however that the value under **Create app** should not be _someflaskapp_, but rather either the default value you were provided, or a unique name of your choise regarding the AD app registration you now are creating.

    ![image](https://user-images.githubusercontent.com/31612826/64259107-bd1dd080-cf28-11e9-9f2a-bbc67aa2d92a.png)

   Click **Ok** and then **Save**.

4) We need to do some small changes to the default settings. Click on ![image](https://user-images.githubusercontent.com/31612826/64259487-6e246b00-cf29-11e9-9cce-d4897cce8bdb.png) in the menu to the far left and then on ![image](https://user-images.githubusercontent.com/31612826/64259956-5c8f9300-cf2a-11e9-8537-c7cf9211ede9.png) in the menu that appears. Search for the app registration you just made and click on the resulting row.

5) Click on ![image](https://user-images.githubusercontent.com/31612826/64260109-952f6c80-cf2a-11e9-84b8-9d6847c46175.png)
and choose the following values:
    - **Enabled for users to sign-in:** Yes
    - **User assigment required:** Yes
   Then click on **Save**.

You have now enabled authentication 🔑 You can check this using e.g. incognito or private tabs in your browser, and go to your previously deployed application.

Note that there is a potential bug in Azure, so you might see the message below when logging in, in which case an Omnia administrator must approve the application.

![image](https://user-images.githubusercontent.com/31612826/64313457-f5b2be00-cfab-11e9-9df7-d4dcbdb80ba0.png)



***
***





# :construction::construction: To be changed :construction::construction:

There is an open issue [regarding Azure web app containers using Docker compose](https://github.com/microsoft/python-sample-vscode-flask-tutorial/issues/17). When that is resolved, step 5) above can be replaced by this:

1) Flip over from the _**Basic**_ tab to the _**Docker**_ tab. Copy the snippet below into a file and temporarily save it on your computer. You can choose any filename, but the file extension should be `.yml`:
    ```yaml
    version: '3'
    services:
      web:
        image: webviz/example_image:latest
        cap_drop:
         - all
        ports:
         - 80:5000
    ```
    Set the options as shown below (under **Configuration file** you upload the file you saved the snippet to):

    ![image](https://user-images.githubusercontent.com/31612826/64237621-ff311d00-cefc-11e9-9ab7-125003b490f4.png)

    You can now delete the file you temporarily saved locally.