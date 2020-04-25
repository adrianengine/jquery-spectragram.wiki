# Register on Instagram Basic Display API and get an Access Token 

This tutorial shows you how to configure an app in the App Dashboard, get a Instagram User Access Token. When you complete the tutorial you will have an access tokens and permissions to use **Spectragram.js**.

## Before You Start

In order to use the plugin you will need:
- A [Facebook Developer Account](https://developers.facebook.com/apps).
- A public [Instagram Account](https://www.instagram.com/?fbclid=IwAR2DQDyKisGKXB678NN4dqMYQJc9KzIrlYrfJrYFOYq2OmYn72DbG3i1PFE) with media, and its user login credentials.

## Step 1: Create a Facebook App

Go to [developers.facebook.com](https://developers.facebook.com/), click **My Apps**, and create a new app. Once you have created the app and are in the App Dashboard, navigate to **Settings > Basic**, scroll the bottom of page, and click **Add Platform**.

![Facebook Developers Page screenshot, highlighting Settings > Basic Menu and Add Platform button](https://user-images.githubusercontent.com/1206844/80067246-1dd33b00-8503-11ea-9358-f90b1e454046.png)

Choose **Website**, add your website’s URL, and save your changes. You can change the platform later if you wish, but for this tutorial, use **Website**.

![Facebook Developers Page screenshot, highlighting Site URL Form Field](https://user-images.githubusercontent.com/1206844/80067414-64c13080-8503-11ea-9c6a-541eecf822e5.png)

## Step 2: Configure Instagram Basic Display

Click **Products**, locate the **Instagram** product, and click **Set Up** to add it to your app.

![image](https://user-images.githubusercontent.com/1206844/80067504-8de1c100-8503-11ea-920d-9de171a78c02.png)

Click **Basic Display**, scroll to the bottom of the page, then click **Create New App**.

![image](https://user-images.githubusercontent.com/1206844/80067539-a05bfa80-8503-11ea-96de-0c8866335ed7.png)

In the form that appears, complete each section using the guidelines below.

| Field                                  	| Action                                                                         	|
|----------------------------------------	|--------------------------------------------------------------------------------	|
| **Display Name**                       	| Enter the name of the Facebook app you just created.                           	|
| **Valid OAuth Redirect URIs**          	| Enter your website’s URL. For example: `https://socialsizzle.heroku.com/auth/` 	|
| **Deauthorize Callback URL**           	| Enter your website’s URL again.                                                	|
| **Data Deletion Request Callback URL** 	| Enter your website’s URL once again.                                           	|
| **App Review**                         	| Skip this section.                                                             	|

## Step 3: Add an Instagram Test User

Navigate to **Roles > Roles** and scroll down to the Instagram Testers section. Click **Add Instagram Testers** and enter your Instagram account’s username and send the invitation.

![image](https://user-images.githubusercontent.com/1206844/80067574-b49ff780-8503-11ea-9dc7-fbb79af53c58.png)

Open a new web browser and go to [www.instagram.com](https://www.instagram.com/?fbclid=IwAR0o3u17Z5QfWDJGXJGhzjJp1miAOTUU0WY2aCcUhCWv_KZEfna-tcGZ0Co) and sign into your Instagram account that you just invited. Navigate to **(Profile Icon) > Edit Profile > Apps and Websites > Tester Invites** and accept the invitation.

![image](https://user-images.githubusercontent.com/1206844/80067606-c386aa00-8503-11ea-9390-be5edd5fae9c.png)

Your Instagram account is now eligible to be accessed by your Facebook app.

## Step 4: Authenticate the Test User

Access the token generator in the **App Dashboard > Products > Instagram > Basic Display** tab.

Click on **Generate Token** button for Instagram Tester user of your app. Please note Tokens can only be generated for public Instagram accounts.

![image](https://user-images.githubusercontent.com/1206844/80068817-def2b480-8505-11ea-9b99-10291700103e.png)

Authenticate if requested, follow the instructions, accept permissions and copy the Access Token it appears.

![image](https://user-images.githubusercontent.com/1206844/80067684-e618c300-8503-11ea-80a2-104d6ce9014b.png)

## Conclusion

That's it, with this Access Token you can configure the [spectragram.js](https://github.com/adrianengine/jquery-spectragram/) plugin.

This guide is based on [Getting Started Tutorial](https://developers.facebook.com/docs/instagram-basic-display-api/getting-started) on Facebook Developers page.