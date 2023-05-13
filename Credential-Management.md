# Open Account settings view
1. Expand the Settings section of the menu
2. Click on the Accounts button

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/f71e10e8-521b-4b87-a5a2-ac46be6163de)

***

# Save changes
Click on the save button to save the changes

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/7fe9a8d2-74ba-44fa-b935-677c564f74fb)

***

# Setting up a user account
1. [Open Account settings view](#open-account-settings-view)

2. Click on the Add button to add a new account entry

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/315e644b-d05e-4479-be0a-e3870c73e81b)

3. Fill in the account information

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/5deed351-8abb-4555-8c22-c0945531a572)

4. Mark the credentials as the active set of credentials. If this is your first credential set, it will be automatically marked as active

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/4c01f2a6-ddac-4593-86fd-7e506116eadd)

5. [Once you're done, save the changes](#save-changes)

***

# Switching between credentials
1. [Open Account settings view](#open-account-settings-view)

2. Click on the favorite button to switch to the desired account

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/a81eca60-a477-44dd-a4e2-9647bb1d8c1e)

3. Once you're done, [save the changes]($save-changes)

***

# Credential storage
- Credentials are encrypted at rest using the [Windows DPAPI](https://en.wikipedia.org/wiki/Data_Protection_API) exposed through the [Protected Data API](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.protecteddata?view=windowsdesktop-8.0)
- Credentials never leave your device
- Credentials are not exposed or logged anywhere in the application
- Credentials are only decrypted when they are being displayed on the screen or when they are passed to the GuildWars executable