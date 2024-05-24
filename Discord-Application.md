# Setup Discord Bot

## Step 1: Create a New Application

1. Visit the Discord Developer Dashboard.  
2. Click the "New Application" button.  
3. Give your application a name of your choice.  

## Step 2: Obtain OAuth Credentials

1. Navigate to the "OAuth2" section of your application.

2. Locate and note down the following variables:
   - Client ID
   - Client Secret

3. Set a redirect URL using the following schema: your_base_url/api/oauth.

    Example:  
    ![OAuth Example](https://github.com/Arteiii/membrs/assets/48642527/f739ab07-fa3a-4de4-a228-41921d71e211)

## Step 3: Configure Your Application

1. Go to the "Config" tab of your application settings.

2. Ensure that the redirect URL matches the one set in the developer dashboard.

    Example:  
    ![Config Example](https://github.com/Arteiii/membrs/assets/48642527/e375c9cb-3f37-45b5-96c3-420beaafa552)

## Step 4: Get the Bot Token

1. Navigate to the "Bot" section in the Discord Developer Dashboard.

2. Reset the token to generate a new one and copy it.

3. (Optional) Uncheck "Public Bot" to restrict bot addition to the bot creator only.

    Example:  
    ![Bot Token](https://github.com/Arteiii/membrs/assets/48642527/d5181564-eb8b-4e49-a23b-088d52b7280f)

## Step 5: Add the Bot to Your Server

1. Go to the "OAuth2" section again and scroll down to the "OAuth2 URL Generator".

2. Select the "Bot" option and then the "Administrator" permission.

3. Copy and open the generated URL to add the bot to your desired server.

    Example:  
    ![OAuth2 URL Generator](https://github.com/Arteiii/membrs/assets/48642527/37a88425-c733-40df-a573-e549fc956915)

4. Select the server where you want your bot to run.

    Example:  
    ![Select Server](https://github.com/Arteiii/membrs/assets/48642527/557b5250-fe4f-4ec6-ae00-b48fc1a4e74f)

## Step 6: Obtain the Guild ID

In Discord, right-click the server icon and select "Copy ID" to obtain the Guild ID. 

Example:  
![Copy Guild ID](https://github.com/Arteiii/membrs/assets/48642527/0fe784c2-ef9a-4560-912d-bcbba40a5484)

> [!TIP]
> If this option is not available, ensure you have enabled Developer Mode in Discord settings.  
> Example:  
> ![Developer Mode](https://github.com/Arteiii/membrs/assets/48642527/371d5c6f-479e-4e69-ad01-2c7bb22d5722)


## Final Step: Save Your Configuration

After entering all necessary information, save your settings to secure them.

> [!IMPORTANT]
> The user interface of the Discord Developer Dashboard may change over time. However, the fundamental steps and processes should remain the same.

The user interface of the Discord Developer Dashboard may change over time. However, the fundamental steps and processes should remain the same.
