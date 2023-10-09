# Install the app
Go to the [Homey app store](https://homey.app/en-us/app/no.kjeet90.powerofthehour/Power-of-the-hour) and install the app on your Homey
# Add a device
After the app is installed you need to add a device from the application

![image](https://user-images.githubusercontent.com/10712631/228904341-57f3d95d-63b4-4cc0-83f5-96a8e4d18218.png)

After the device has been added it will look like this, but it won't do anything until you add flows.

![image](https://user-images.githubusercontent.com/10712631/234362421-eeb05492-cb90-4d43-8fb3-fa6a4fa7979d.png)

# Setting up required flows
## Consumption flow
The next thing that is required is to add a flow to update the device with consumption, from e.g. a power meter. It's **VERY IMPORTANT** that it updates as often as it possibly can. Failing to update often will result in incorrect values. Using a Tibber Pulse it should be set to the lowest possible, 5 seconds. Here is the required flow using a Tibber Pulse:

![image](https://user-images.githubusercontent.com/10712631/228904941-784b8197-e215-46d8-b4ca-b719e93ce4fd.png)

## Price flow
If you also update the device with the power price, it will calculate cost based on your consumption too.

You need to use an app that can fetch the power price (e.g: [PBTH](https://homey.app/en-us/app/com.gruijter.powerhour/Power-by-the-Hour/)) and update the POTH device via a flow, like shown below.

![image](https://user-images.githubusercontent.com/10712631/228905451-4c47eea0-8a5a-4c79-95ec-04d248d37a40.png)

## Device with values
When all above is done, and the flows have run, your device should now have some values

![image](https://user-images.githubusercontent.com/10712631/234362249-f5ee8a6a-8cff-4aeb-8f62-34de42c37284.png)

You can read more about the device capabilities [here](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-capabilities).

# Next step
[Now it's time to configure the device setting to fit your needs.](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings)
