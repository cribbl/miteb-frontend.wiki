1. Open the [Firebase Console](https://console.firebase.google.com/)
2. Click on Create Project and enter the details, no need to setup analytics.
3. Click on add Firebase to your web app button. Enter a nickname for your app, no need to setup firebase hosting.
4. In the Firebase Console click on project settings and navigate to **Service accounts** and click on **Generate new Private Key**.
5. Copy the downloaded key to the base folder of the project and rename the file to **config.json**
6. In **setup.js** change the **database URL**, you'll get the database URL from the Service account tab in Firebase console.
7. Run **node setup.js** to initialize dummy data in your Firebase DB. Check database Tab in your Firebase Project console to check whether or not nodes were created.
8. **TODO** In the **.env** file set the(you can find most of these configs in the config.json file) 
    * Path to firebase config
    * Firebase Database URL
    * Firebase Private Key
    * Firebase Client Email
    * Firebase Project ID
    * Firebase Storage Bucket - For this you have to setup Storage in Firebase Project Console.