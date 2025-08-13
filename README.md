# University Timetable Tool

This is a full-stack university timetable planning tool. The frontend is built with HTML, CSS, and vanilla JavaScript, and it uses Firebase for its backend services (Authentication and Firestore).

## Getting Started

To run this project, you'll need to set up a Firebase project and a simple local web server.

### 1. Set up Firebase

1.  **Create a Firebase Project:**
    *   Go to the [Firebase Console](https://console.firebase.google.com/).
    *   Click "Add project" and follow the on-screen instructions.

2.  **Create a Web App:**
    *   In your new project's dashboard, click the web icon (`</>`) to add a new web app.
    *   Give your app a nickname and click "Register app".
    *   Firebase will provide you with a `firebaseConfig` object. Copy these credentials.

3.  **Update `script.js`:**
    *   Open the `script.js` file in this project.
    *   Find the `firebaseConfig` object at the top of the file.
    *   Replace the placeholder values with the credentials you copied from your Firebase project.

4.  **Enable Anonymous Authentication:**
    *   In the Firebase Console, go to the "Authentication" section (under "Build").
    *   Click the "Sign-in method" tab.
    *   Click on "Anonymous" and enable it.

5.  **Set up Firestore:**
    *   In the Firebase Console, go to the "Firestore Database" section (under "Build").
    *   Click "Create database".
    *   Start in **test mode**. This will allow open access for now. For production, you will want to set up proper security rules.
    *   Choose a location for your database.

### 2. Run the Project Locally

Since the application uses ES modules, you need to serve the files from a local web server. You cannot simply open `index.html` in your browser from the file system.

1.  **Using Python's built-in server (if you have Python installed):**
    *   Open your terminal or command prompt.
    *   Navigate to the root directory of this project.
    *   Run the following command:
        ```bash
        python -m http.server
        ```
    *   Open your browser and go to `http://localhost:8000`.

2.  **Using Node.js `http-server`:**
    *   If you have Node.js installed, you can install `http-server`:
        ```bash
        npm install -g http-server
        ```
    *   In your terminal, navigate to the root directory of this project.
    *   Run the server:
        ```bash
        http-server
        ```
    *   Open your browser and go to the URL provided by `http-server` (usually `http://localhost:8080`).

Once the application is running, it will automatically generate a unique workspace ID in the URL. You can use this URL to collaborate with others in real-time.
