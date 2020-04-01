`.env` for frontend
```
REACT_APP_API_KEY=<your_firebase_project_apiKey>
REACT_APP_AUTH_DOMAIN=<your_firebase_project_authDomain>
REACT_APP_DATABASE_URL=<your_firebase_project_databaseURL>
REACT_APP_PROJECT_ID=<your_firebase_project_projectId>
REACT_APP_STORAGE_BUCKET=<your_firebase_project_storageBucket>
REACT_APP_MESSAGING_SENDER_ID=<your_firebase_project_messagingSenderId>
```

`.env` for backend
```
NODE_ENV=local
AWS_ACCESS_KEY_ID=<your_aws_accessKeyId>
AWS_SECRET_ACCESS_KEY=<your_aws_secretAccessKey>
AUTHORIZATION_SECRET=<your_random_secret_key>
PATH_TO_FIREBASE_CONFIG=../config.json
FIREBASE_DATABASE_URL=<your_firebase_project_databaseURL>
FIREBASE_PRIVATE_KEY=<your_firebase_privateKey>
FIREBASE_CLIENT_EMAIL=<your_firebase_clientEmail>
FIREBASE_PROJECT_ID=<your_firebase_projectID>
FIREBASE_STORAGE_BUCKET=<your_firebase_storageBucket>
SENDER_EMAIL=<your_gmail_id>
SENDER_EMAIL_PASSWORD=<your_gmail_password>
```
**NOTE**: 
- Don't enter the values in quotes.
- Angle brackets shown above shouldnt be included.
- You can find the values of environment variables for frontend on navigating to the project settings of your firebase project console. The general tab should contain all the necessary values.
- No need to enter `REACT_APP_STORAGE_BUCKET`, `REACT_APP_MESSAGING_SENDER_ID`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AUTHORIZATION_SECRET` and `FIREBASE_STORAGE_BUCKET`.
- For rest of the `FIREBASE_*` environment variables you will find the required values in the `config.json` file downloaded while [creating firebase project](create-firebase-project)