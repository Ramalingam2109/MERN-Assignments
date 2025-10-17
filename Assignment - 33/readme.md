# Assignment: Deploying Frontend HTML/CSS/JS Application to Firebase Hosting

## Objective
The objective of this assignment is to deploy a frontend HTML/CSS/JavaScript application to Firebase Hosting, a platform that allows hosting static web content with ease.

## Requirements

1. **Frontend HTML/CSS/JavaScript Application:**
   - Create a frontend web application using HTML, CSS, and JavaScript.
   - Include multiple HTML pages, CSS stylesheets, and JavaScript files as needed to demonstrate the functionality and design of your application.

2. **Setup Firebase Account and Project:**
   - Create a Google account if you don't have one already.
   - Go to the Firebase Console (https://console.firebase.google.com/) and create a new project.
   - Install the Firebase CLI globally on your machine using npm:
     ```bash
     npm install -g firebase-tools
     ```

3. **Initialize Firebase Hosting:**
   - Navigate to your frontend application directory in the terminal.
   - Run the following command to initialize Firebase Hosting and connect it to your Firebase project:
     ```bash
     firebase login
     firebase init hosting
     ```
   - Follow the prompts to select your Firebase project and configure Firebase Hosting settings.

4. **Deploy to Firebase Hosting:**
   - Build your frontend application (if required) using any build tools like webpack or simply ensure that your HTML/CSS/JavaScript files are ready for deployment.
   - Run the following command to deploy your frontend application to Firebase Hosting:
     ```bash
     firebase deploy --only hosting
     ```
   - Firebase will provide you with a unique hosting URL where your application is deployed.

5. **Testing the Deployment:**
   - Visit the deployed URL provided by Firebase Hosting to test your deployed frontend application.
   - Verify that your application functions as expected in the Production environment.

## Submission Guidelines

1. **Source Code Submission:**
   - Submit the source code of your frontend HTML/CSS/JavaScript application, including all necessary files and dependencies.
   - Ensure your code is well-organized, commented, and follows best practices.

3. **Deployment Evidence:**
   - Include screenshots or logs showing the successful deployment of your frontend application on Firebase Hosting.
   - Provide the deployed URL where the application can be accessed.
