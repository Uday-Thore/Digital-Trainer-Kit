# Digital Trainer Kit - deploy to Google (Firebase Hosting)
1. Go to https://console.firebase.google.com -> Add project (free Spark plan is enough).
2. On your computer:  npm i -g firebase-tools
3. In this folder:    firebase login
                      firebase init hosting   (choose your project; public dir "."; single-page: No; don't overwrite index.html)
                      firebase deploy
Your site goes live at https://<project-id>.web.app
