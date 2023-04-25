# Settings
At first glance the settings might be alot and look a bit confusing, but really it isn't very complicated. It's all explained on this page.

![image](https://user-images.githubusercontent.com/10712631/228907686-020e3b2b-12dd-40d5-9721-f15e6d46e7d8.png)

# Consumption notifications
![image](https://user-images.githubusercontent.com/10712631/228907805-354e9d25-52ce-4b07-8880-9c271019a370.png)

## Consumption limit (Wh)
This is the consumption limit your goal is to stay below this hour. If you exceed this limit the following flow card will trigger, given that the time is between the *Earliest after (minutes)* and *Latest before (minutes)* and the *Notification enabled* is enabled.

![image](https://user-images.githubusercontent.com/10712631/228908976-72b5d2b2-0bcb-4757-beaa-6b15faab8a01.png)

## Earliest after (minutes)
This is how early the app will be allowed to trigger a notification about high consumption.
Setting this value to for example 30, the app will not notify if you exceed the consumption limit within the first 30 minutes of the hour.

## Latest before (minutes)
This is how late the app will be allowed to trigger a notification about high consumption.
Setting this value to for example 50, the app will not notify if you exceed the consumption limit within the last 10 minutes of the hour.

## Notification enabled
If you don't want the flow card to trigger you can disable this setting. The limits and flow card can stay, but it will not trigger.

# Prediction notification - consumption

![image](https://user-images.githubusercontent.com/10712631/228910707-fd6334a5-bcab-4eed-a55b-c098e2fd3359.png)

## Predicted consumption limit (Wh)
This is the estimated consumption limit your goal is to stay below. If you exceed this limit the following flow card will trigger, given that the time is between the *Earliest after (minutes)* and *Latest before (minutes)* and the *Notification enabled* is enabled, just the same as the *Consumption limit (Wh)*. The difference for this is that this is a prediction of what your total consumption by the end of the hour will be, based on your previous reported and current consumption is. This will give you the option to reduce your consumption before it's too late to go past your *Consumption limit (Wh)*.

![image](https://user-images.githubusercontent.com/10712631/228911500-c51a2351-33f5-4f29-95c5-973acf86a10f.png)

## Earliest after (minutes)
This is how early the app will be allowed to trigger a notification about high predicted consumption.
Setting this value to for example 30, the app will not notify if you exceed the predicted consumption limit within the first 30 minutes of the hour.

## Latest before (minutes)
This is how late the app will be allowed to trigger a notification about high predicted consumption.
Setting this value to for example 50, the app will not notify if you exceed the predicted consumption limit within the last 10 minutes of the hour.

## Notification enabled
If you don't want the flow card to trigger you can disable this setting. The limits and flow card can stay, but it will not trigger.

## Reset below (Wh)
When the predicted notification has been triggered, and you start to reduce your consumption, it can reset the notification if your predicted consumption gets below this limit. This means you've reduced your consumption enough that you can turn your heating back on and still likely stay within your set limit. If your predicted consumption then goes above the *Predicted consumption limit (Wh)* again it will trigger once more to reduce your consumption. It's important to not have these two settings too close, in my own experience for staying within a 5000 Wh limit 4500 on *Predicted consumption limit (Wh)* and 3500 on *Reset below (Wh)* is workig very well.

![image](https://user-images.githubusercontent.com/10712631/228913754-468ebfb6-29da-40c1-8b67-500262907df9.png)

## Notify reset on new hour
If this is enabled it will trigger the reset card above when a new hour starts, given that the predicted consumption notification is active and the *Transfer to next hour* setting is disabled. Then you can turn your heating back on since it's a new hour and your hourly consumption has been reset.

## Transfer to next hour
Enabling this lets the predicted consumption notification be active until it actually drops below the *Reset below (Wh)* limit, even if that means it has to follow to a new hour before dropping below.

# Cost notification
![image](https://user-images.githubusercontent.com/10712631/234351090-61c1a02b-3f35-4960-8d06-149fdd3bc982.png)

## Cost limit (kr)
This is the cost limit your goal is to stay below this hour. If you exceed this limit the following flow card will trigger, given that the time is between the *Earliest after (minutes)* and *Latest before (minutes)* and the *Notification enabled* is enabled.

![image](https://user-images.githubusercontent.com/10712631/234351712-9d8c0a0d-288f-4590-ad57-311683557bb1.png)


## Earliest after (minutes)
This is how early the app will be allowed to trigger a notification about high cost.
Setting this value to for example 30, the app will not notify if you exceed the cost limit within the first 30 minutes of the hour.

## Latest before (minutes)
This is how late the app will be allowed to trigger a notification about high cost.
Setting this value to for example 50, the app will not notify if you exceed the cost limit within the last 10 minutes of the hour.

## Notification enabled
If you don't want the flow card to trigger you can disable this setting. The limits and flow card can stay, but it will not trigger.

# Prediction notification - cost
![image](https://user-images.githubusercontent.com/10712631/234353694-3f1e647c-ae38-45ad-bf7c-a94be1734882.png)


## Prediction cost limit (kr)
This is the estimated cost limit your goal is to stay below. If you exceed this limit the following flow card will trigger, given that the time is between the *Earliest after (minutes)* and *Latest before (minutes)* and the *Notification enabled* is enabled, just the same as the *Cost limit (Wh)*. The difference for this is that this is a prediction of what your total cost by the end of the hour will be, based on your previous reported and current consumption is, and the power price this hour. This will give you the option to reduce your consumption before it's too late to go past your *Cost limit (kr)*.

![image](https://user-images.githubusercontent.com/10712631/234352572-ea701ced-d18a-42e7-8b14-fc4a3edcd44c.png)

## Earliest after (minutes)
This is how early the app will be allowed to trigger a notification about high predicted cost.
Setting this value to for example 30, the app will not notify if you exceed the predicted cost limit within the first 30 minutes of the hour.

## Latest before (minutes)
This is how late the app will be allowed to trigger a notification about high predicted cost.
Setting this value to for example 50, the app will not notify if you exceed the predicted cost limit within the last 10 minutes of the hour.

## Notification enabled
If you don't want the flow card to trigger you can disable this setting. The limits and flow card can stay, but it will not trigger.

## Reset below (kr)
When the predicted notification has been triggered, and you start to reduce your consumption, it can reset the notification if your predicted cost gets below this limit. This means you've reduced your consumption enough that you can turn your heating back on and still likely stay within your set limit. If your predicted cost then goes above the *Predicted cost limit (kr)* again it will trigger once more to reduce your consumption. It's important to not have these two settings too close. How fast they will trigger will of course have a close relation to the power price. The higher the power price, the faster you will exceed your limits.

![image](https://user-images.githubusercontent.com/10712631/234353195-42df1580-3f1f-446a-bc56-cebe078a953f.png)

## Notify reset on new hour
If this is enabled it will trigger the reset card above when a new hour starts, given that the predicted cost notification is active and the *Transfer to next hour* setting is disabled. Then you can turn your heating back on since it's a new hour and your hourly cost has been reset.

## Transfer to next hour
Enabling this lets the predicted cost notification be active until it actually drops below the *Reset below (kr)* limit, even if that means it has to follow to a new hour before dropping below.

# Advanced
![image](https://user-images.githubusercontent.com/10712631/228915078-fce41a91-572e-4a85-a2f0-dbdd87ac2a3c.png)

## Prediction method
You can choose between two way of using the historic data to predict your consumption and cost: *Age (minutes)* or *Count*.
If you set a higher number here, the slower the system will react to changes in consumption. Ususally the default values here work just fine.
### Age (minutes)
Selecting this causes the device to only use reading that are newer than the value set. If you have it set to 5 it will not use a reading that is 6 minutes old. It will use all readings reported in the last 5 minutes.
### Count
Here it will use a fixed number of readings, but it will ignore the age of them. If you have 100 readings reported the last minute it will still just use the 5 latest.

## History
The amount of readings stored by the app. Setting *Prediction method* to *Count* requires this number to be higher.
