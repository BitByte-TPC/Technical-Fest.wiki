# Welcome to the Technical-Fest wiki!

## How to generate the google-services.json file.

### Create a Firebase Project.
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click on **Add project**.
3. Enter the name _TechnicalFest_
4. Click on **Continue**
5. toggle the **Enable Google Analytics for this project** to on and Click on **Continue**
6. _Choose or create a Google Analytics account_ and then Click on **Continue**.
7. Firebase will start making a project wait until it finishes and then  Click on **Continue**

### Connect your Android App.
1. Select Android from **Add an App**.
2. Enter **com.priyanshnama.technical_fest** in Android Package name.
3. **Technical-Fest** in App nickname.
4. Now open your Android Studio and load the project.
5. Click on **Gradle** in the Right Side Panel.
6. Go to Technical-Fest > Tasks > Android > Signing Report and double Click on it.
7. Get your Debug signing certificate **SHA-1** value from the window which shows you the result(Report).
8. Paste it in the Debug signing certificate SHA-1 (optional) box.
9. Click on **Register App**.
10. Now click on **Download google-services.json**.
11. Now paste the downloaded file into _\Technical-Fest\app folder_.
12. Click on **Next**.
13. Click on **Next** as the dependencies are already included.
14. Now **run your app** and let it configure the app (click on skip this step if it does't works).

### Activate services in Console

#### Authentication
1. Go to **Authentication** from Left Side panel and click on **Sign-in method**.
2. Click on **Google** and enable it.
3. Provide **Technical-Fest** as the public facing name and **your email** for support.
4. Click on **Save**.

#### Database
1. Go to **Firestore** from the Left Side panel and Click on **Create Database**.
2. Start in **Production Mode** and click **Next**.
3. Select the nearest loction of Firestore to you. (**asia-south 1** for INDIA).
4. Click on **Enable**
5. Make a collection by **collection id = users**.
6. Give **Document id = sample** with the following fields, email(String), name(String), festId(String), pass(Integer), use any sample data for instance.
7. Now add the following data -  [Data](https://docs.google.com/document/d/1ETyoFDYUlvc2Rcod6dZLL5B0rXeqMlrvuRoCNvB3TDo/edit?usp=sharing) (This file will be updated as the project progresses.)
8. Now go to Rules and add rules as described in the doc file.
9. Do the same for Storage.