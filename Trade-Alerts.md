Daybreak can monitor the [Kamadan](https://kamadan.gwtoolbox.com) and [Ascalon](https://ascalon.gwtoolbox.com) trade messages and alert the user when a trade message meets certain requirements.

# Accessing Alerts View

1. Expand the Trade menu section and click on the Alerts button

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/20b1e883-3114-4099-a622-024620e50c75)

2. A list of trade alerts will appear on the main screen

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/9c8774a1-2d07-4533-8c3c-53613f7ce909)

# Creating a new alert

1. [Access the Alerts View](#accessing-alerts)
2. Click on the 'Plus' button in the top right corner

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/4b3a285c-b292-4195-ae70-3fdcb867e623)

3. Adjust the name of the alert

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/b26d3225-ea2f-4255-9f0f-07caccb985e4)

4. [Enable the alert](#enable-an-alert)
5. Adjust the message and sender search
5.1 If you want to trigger by message body, write your trigger words in the 'Message Search' text box

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/0f20285f-c2d7-4fa0-8901-d689dfe458bf)

5.2 If you want to trigger by sender, write your trigger words in the 'Sender Search' text box

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/f564d315-7f05-4f19-a5b1-c4311b76f085)

5.3 If you want more complex triggers, write a [Regex](https://en.wikipedia.org/wiki/Regular_expression) that can will be used to match on the Message or Sender part of the trade message. To mark the trigger as Regex, flip the 'Is Regex' toggle to 'On'

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/aaae50a6-9b64-4ef7-a254-ad036ea87db6)


# Enabling an alert

1. [Access the Alerts View](#accessing-alerts)
2. Click on the desired alert
3. Flip the 'Enabled' toggle to On

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/d556f976-6c36-4b0a-87c9-1981197889d7)

# Disabling an alert

1. [Access the Alerts View](#accessing-alerts)
2. Click on the desired alert
3. Flip the 'Enabled' toggle to Off

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/d556f976-6c36-4b0a-87c9-1981197889d7)

# Deleting an alert

1. [Access the Alerts View](#accessing-alerts)
2. Click on the 'Bin' button on the desired alert

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/0941876c-3e2c-4b2e-9ed1-a2df1a3f3bdd)

# Triggering alerts

Once alerts are Enabled, they will automatically trigger based on the [alert rules](#creating-a-new-alert). When an alert is triggered, a [notification](https://github.com/AlexMacocian/Daybreak/wiki/Notifications) will pop up mentioning the source trade chat (Kamadan/Ascalon) and the trade details.

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/f2c1e953-e9e2-4b7c-8ae0-f3089afe0d3b)

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/ec27d5b6-a20e-48fe-ba65-5e2abc486117)

Clicking on the notification will open a window with the trade details

![image](https://github.com/AlexMacocian/Daybreak/assets/19384932/03b014b6-cbf0-440e-a015-45af3bd2ab31)

If dismissed, the alerts can be found in the [Notifications tab](https://github.com/AlexMacocian/Daybreak/wiki/Notifications#all-notifications)
