# Location-Based Services and Networking

Location-based services let an app use a device’s estimated position to provide features such as directions, nearby search results, and delivery tracking. A smartphone can estimate its location using GPS signals, nearby Wi-Fi networks, and cell towers. The app needs the user’s permission to access that location. Networking allows the app to exchange information over the internet, such as requesting a route or sharing a delivery driver’s latest position (Nield, 2018; Ieremenko, n.d.).

## Tutorial: Build and Test a Parking Spot Finder

MIT App Inventor’s *Where’s My Car?* project shows how to save a parking spot and get directions back to it. It uses `LocationSensor` to get the phone’s coordinates, `TinyDB` to save them on the device, and `ActivityStarter` to open the map app (MIT App Inventor, n.d.).

1. **Import the project.** Download the `.aia` file from the [MIT App Inventor tutorial](https://621.tweb.appinventor.mit.edu/explore/ai2/wheres-my-car). In App Inventor, select **Projects → Import project (.aia) from my computer** and choose the downloaded file.
2. **Connect your Android device.** In App Inventor, select **Connect → AI Companion**. Scan the QR code with the MIT AI2 Companion app and allow location access when prompted.
3. **Save a parking spot.** Wait for the app to display your current location, then tap the button that remembers it. `TinyDB` saves the latitude and longitude on the device.
4. **Get directions back.** Move to a different spot and tap the directions button. Check that the map opens with your saved parking spot as the destination.
5. **Check that the location stays saved.** Close the app and reopen it on the same device. Confirm that you can still get directions to the saved spot.

## Applying This to SyncShift

In SyncShift, I could add a **Get Directions** button to each scheduled shift. When an employee taps it, the app would send the saved worksite address to the phone’s map app. This would help employees find unfamiliar locations when covering shifts. The shift screen would also show the worksite address so employees can still view it if they decline location access.

## References

Ieremenko, D. (n.d.). *Geolocation app development: How to use location intelligence to improve customer experience and operations*. MindK. https://www.mindk.com/blog/build-a-geolocation-app/

MIT App Inventor. (n.d.). *Where’s my car?* https://621.tweb.appinventor.mit.edu/explore/ai2/wheres-my-car

Nield, D. (2018, September 3). *How location tracking actually works on your smartphone*. Gizmodo. https://gizmodo.com/how-location-tracking-actually-works-on-your-smartphone-1828356441