# Getting started

## Add a device
The first thing you need to do is to add a device from the application

![image](https://user-images.githubusercontent.com/10712631/228904341-57f3d95d-63b4-4cc0-83f5-96a8e4d18218.png)

After the device has been added it will look like this, but it won't do anything until we add flows.

![image](https://user-images.githubusercontent.com/10712631/228904654-1ec77473-449a-44de-b466-79a16c6deb1c.png)


## Setting up required flows
### Consumption flow
The next thing that is required is to add a flow to update the device with consumption, from e.g. a power meter. Here using a Tibber Pulse:

![image](https://user-images.githubusercontent.com/10712631/228904941-784b8197-e215-46d8-b4ca-b719e93ce4fd.png)

### Price flow
If you also update the device with the power price, it will calculate cost based on your consumption too.

![image](https://user-images.githubusercontent.com/10712631/228905451-4c47eea0-8a5a-4c79-95ec-04d248d37a40.png)

### Device with values
When all above is done, and the flows have run, your device should now have some values

![image](https://user-images.githubusercontent.com/10712631/228905706-ace171b9-1310-438a-bafc-c18af766b947.png)

[Now it's time to configure the device setting to fit your needs.](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings)
