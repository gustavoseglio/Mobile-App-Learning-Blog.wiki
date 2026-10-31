# Welcome to the Mobile-App-Learning-Blog wiki!

## Creating a Simple App with MIT App Inventor and GitHub

Building an app can seem difficult at first, especially without much programming experience. MIT App Inventor makes the process easier by allowing users to design an app and connect blocks instead of typing code. GitHub helps organize the project and provides a place to explain how it works. This tutorial shows how to create a simple study reminder app, test and install it, and document it using a GitHub Wiki.

## Step 1: Start a Project

Go to [[MIT App Inventor](https://appinventor.mit.edu/)](https://appinventor.mit.edu/) and click **Create Apps**. Sign in with a Google account, then select **Projects → Start new project**. Name the project **StudyStarter**.

The app will have a simple purpose: display a study reminder when someone taps a button. This is a good starting point because it introduces basic app design and programming without making the project too complicated.

## Step 2: Design the App

In the **Designer** section, add two labels and two buttons from the User Interface menu.

Set their text as follows:

- First label: “Welcome to StudyStarter!”
- Second label: “Tap the button for a study reminder.”
- First button: “Start Studying”
- Second button: “Reset”

Rename the second label **MessageLabel**, the first button **StudyButton**, and the second button **ResetButton**. These names will make the components easier to identify when adding the programming blocks.

You can also change the colors and font sizes. Keep the design simple so the instructions and buttons are easy to read.

## Step 3: Add the Blocks

After designing the screen, open the **Blocks** section. This is where you tell the app what to do.

Click **StudyButton** and drag the **when StudyButton.Click** block into the workspace. Inside it, add **set MessageLabel.Text to** and connect a text block with this message:

“Focus on one task for 25 minutes, then take a short break.”

Next, add **when ResetButton.Click**. Inside that block, set **MessageLabel.Text** back to:

“Tap the button for a study reminder.”

Now, the first button shows the reminder, and the Reset button brings back the original message. This is an example of event-driven programming because clicking a button causes something to happen (Massachusetts Institute of Technology [MIT], n.d.-a).

## Step 4: Install the Companion App and Test

To test the project on an Android phone, install **MIT AI2 Companion** from Google Play. Make sure the phone and computer are connected to the same Wi-Fi network.

On the computer, select **Connect → AI Companion** in MIT App Inventor. Open the Companion app on the phone and scan the QR code shown on the computer screen. You can also enter the connection code manually (MIT, n.d.-b).

Once the app appears on the phone, tap **Start Studying**. The study reminder should appear. Then tap **Reset** to check that the original message returns.

Testing both buttons helps confirm that the blocks are connected correctly. If a button does not work, return to the Blocks section and check its instructions.

## Step 5: Build and Install the App

After testing, select **Build → Android App (.apk)** and follow the instructions to download the installation file (MIT, n.d.-c).

Transfer the APK file to the Android phone and open it. The phone may ask for permission to install an app from that source. Allow the installation only for the file you created.

Once installed, open StudyStarter from the phone’s app list and test both buttons again. This step shows the difference between testing through the Companion and installing the app itself. APK files work on Android devices, so this installation method does not work on an iPhone.

## Step 6: Add the Project to [GitHub](https://github.com/)

Sign in to [GitHub](https://github.com/) and create a public repository called **StudyStarter**. Select the option to add a **README** file.

A repository is a place to keep project files. The README gives visitors a quick explanation of the project. For this app, it can explain that StudyStarter displays a reminder to help students begin a study session.

To save the editable project, return to MIT App Inventor and select **Projects → Export selected project (.aia) to my computer**. Then upload that file to GitHub using **Add file → Upload files**.

The **AIA file** is the editable project, while the **APK file** is used to install the app on Android.

When saving the upload, enter a short commit message, such as “Add StudyStarter project.” A commit records a change so you can keep track of updates.

## Step 7: Create the GitHub Wiki

Inside the repository, open the **Wiki** tab and click **Create the first page**. Add a title, paste your instructions into the editor, and save the page.

The Wiki gives readers a place to follow the tutorial and understand how the app works. GitHub allows users to create and edit these pages directly on its website (GitHub, n.d.).

After saving, copy the Wiki link to share or submit the tutorial.

## Conclusion

This project brings together app design, installation, and documentation. MIT App Inventor helps beginners create an app using visual blocks. Testing and installing the app helps check that it works, while GitHub keeps the project files and instructions organized. Even a simple app like StudyStarter can help someone understand the basic steps involved in developing and sharing an application.





## References

GitHub. (n.d.). *Adding or editing wiki pages*. https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages

Massachusetts Institute of Technology. (n.d.-a). *User interface*. MIT App Inventor. https://ai2.appinventor.mit.edu/reference/components/userinterface.html

Massachusetts Institute of Technology. (n.d.-b). *Connect your phone or tablet over WiFi*. MIT App Inventor. https://appinventor.mit.edu/explore/ai2/setup-device-wifi

Massachusetts Institute of Technology. (n.d.-c). *Save your app on your phone*. MIT App Inventor. https://appinventor.mit.edu/explore/ai2/build