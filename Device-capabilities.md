The following are the capabilities available for the Power of the Hour device.

## Consumption this hour
![image](https://user-images.githubusercontent.com/10712631/234354518-93d0a9ac-6662-4fd5-b96e-c2c205f57ebf.png)

This tells you your consumption so far this hour. This is calculated by the values reported to the device with the [*Update consumption with* flow-card](https://github.com/kjeet90/homey-power-of-the-hour/wiki#consumption-flow)

## Consumption notification trigged
![image](https://user-images.githubusercontent.com/10712631/234354763-eb9d1889-c587-4892-b4df-022b635963ed.png)

This lets you know if the consumption notification trigger is activated.

## Predicted consumption
![image](https://user-images.githubusercontent.com/10712631/234354905-4d570aea-aa79-43d8-9345-f275d4c6472f.png)

This is what your consumption will end up being by the end of the hour if you continue your current consumption. This is based on your previous reported and current consumption. To adjust the reactivity of this capability ([and flow trigger](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#predicted-consumption-limit-wh)) read about this in the [prediction method under Advanced settings](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#prediction-method)

## Predicted consumption notification trigged
![image](https://user-images.githubusercontent.com/10712631/234356678-0fb3ae59-9d82-45c7-99f2-107e092b218d.png)

This lets you know if the predicted consumption notification trigger is activated. This can reset if your predicted consumption go below your [reset setting](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#reset-below-wh)

## Peak this hour
![image](https://user-images.githubusercontent.com/10712631/234357001-f0a79916-c79b-42a4-b771-aac6bb6af540.png)

This is the highest reported consumption during this hour.

## Consumption previous hour
![image](https://user-images.githubusercontent.com/10712631/234357157-89c4ad80-406c-4faa-84b1-ec90384e87cf.png)

This is your total consumption for the previous hour.

## Cost this hour
![image](https://user-images.githubusercontent.com/10712631/234357317-0409a22c-768d-4832-b193-e67e01f353bb.png)

This is how much your consumption has cost you so far this hour, based on the reported electricity price.

## Cost notification trigged
![image](https://user-images.githubusercontent.com/10712631/234357577-eb9c0514-cb8e-4a3a-8839-1fdb402c6f59.png)

This lets you know if the cost notification trigger is activated.

## Predicted cost
![image](https://user-images.githubusercontent.com/10712631/234357709-01d7fa28-5e5b-4c24-9aa6-af7d80d27cab.png)

This is what your cost will end up being by the end of the hour if you continue your current consumption. This is based on your previous reported and current consumption and the electricity price. To adjust the reactivity of this capability ([and flow trigger](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#prediction-cost-limit-kr)) read about this in the [prediction method under Advanced settings](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#prediction-method)

## Predicted cost notification trigged
![image](https://user-images.githubusercontent.com/10712631/234358130-2d055f26-8606-4e95-8441-d78586630cef.png)

This lets you know if the predicted consumption notification trigger is activated. This can reset if your predicted consumption go below your [reset setting](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#reset-below-kr)

## Price
![image](https://user-images.githubusercontent.com/10712631/234358488-34f6b5e8-f681-4fe8-8f25-73cf023fc593.png)

This is what you have reported as your electricity price this hour. This is done through the [*Update price with* flow-card](https://github.com/kjeet90/homey-power-of-the-hour/wiki#price-flow)

## Cost previous hour
![image](https://user-images.githubusercontent.com/10712631/234359271-6b21f41b-a5ad-42dd-8074-9bdf5e1b8305.png)

This was the cost of your consumption in the previous hour. This is calculated by the electricity price and consumption reported.

## Power available - Consumption limit
![image](https://user-images.githubusercontent.com/10712631/234359479-62def064-564b-4840-8fa6-fe3e199583dd.png)

Based on your previously reported and current consumption, this is how much power you can use continuously for the rest of the hour to just hit your [*Consumption limit*](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#consumption-limit-wh). If your consumption limit is set to 5000Wh and you have used 1000Wh after the first 30 minutes of the hour it means you have 4000Wh remaining for the last 30 minutes of this hour. Then you can continuously use 4000Wh / 0.5h = 8000W for the remaining half hour to still just reach your limit of 5000Wh. You will often notice this number increase the closer you get to the end of the hour, if you haven't exceeded your limit.

## Power available - Predicted consumption limit
![image](https://user-images.githubusercontent.com/10712631/234360763-666eec21-025d-4f87-8381-346de179eea6.png)

Based on your previously reported and current consumption, this is how much power you can use continuously for the rest of the hour to just hit your [*Predicted consumption limit*](https://github.com/kjeet90/homey-power-of-the-hour/wiki/Device-settings#predicted-consumption-limit-wh). The calculations are the same as in the *Power available - Consumption limit* mentioned above.