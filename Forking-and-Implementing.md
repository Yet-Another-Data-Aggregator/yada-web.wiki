# Intro
This repository is not a usable system immediately after forking. The following details what must be changed before building and deploying.

# Implementing the datastore
By default there is an example Firestore implementation provided in `src/scripts/implementation.ts`. If you are using Firestore you will need to:
1. Ensure that your firestore is setup to accept email and password authentication. 
2. Replace the `firebaseConfig` object in `src/scripts/FireAdmin.ts` with your own authentication object. This object is the regular access object that firestore provides for web api access. Our application runs without a dedicated backend. This second configuration allows for two separate instances of a `fireAuth` object, which is used to register users. 
3. Run the setup script located `TODO: complete` to initiate the necessary collections and documents. This will also register the owner of the site.
4. We do not provide an emailing or sms service. To send emails and sms you must watch the collection `Notifications` and implement sending the emails and sms yourself. You will likewise need to check which users are subscribed to which equipment, based on their User documents. 

## Improvements to the Firestore implementation 
1. If you so choose, the `FireAdmin.ts` file can be removed, and a document can be created to store emails of users registered to access the system. Then there can be a register account form that verifies the useremail from this document before submitting the registerUser call to firestore. 
2. Alternatively, `FireAdmin.ts` can be removed if a dedicated backend using the FireAdmin api is implemented to manage user accounts.

# Using a different datastore
- If you want to use a different database/datastore, you will need to re-implement every function in `/src/scripts/Implementation.ts` to use your database. The functions marked as '--Required--' must exist, remain unchanged in the arguments they accept and their return type. Please read through the file carefully to understand what this entails. Any additional functions, files may be created. 
- The reducers to store data in redux will likewise need to be re-written, as will the type definitions. All of which can be found in `/src/store/`. 
- We rely heavily on Firestore's update handlers to automatically download changed/new data in the datastore, which then gets synced to redux in `Implementation.ts`. Live syncing data is not necessary, however without it the user will need to reload the page to view changes in the system. 
- There may be additional factors required in implementing this with another database. For any inquiries please leave an issue on this repository. However, we cannot guarantee a swift response or a solution.

