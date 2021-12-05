# Uploading photos to Firebase Storage:
## References:
https://www.instamobile.io/mobile-development/react-native-firebase-storage/

https://www.youtube.com/watch?v=fdcruaIiQxc&ab_channel=FarhanFarooq

https://firebase.google.com/docs/storage?authuser=0

* Now that the PostListings button is working (except for photos), we need a way for the user to be able to upload a photo from their device. However, that will only add the local uri path to the Firestore collection. We're thinking it needs to be uploaded to Storage first, and then have the collection reference the stored image. 

Uploading Images to Cloudinary in React Native Using Cloudinary's API

* Used Cloudinary to save data from local and fetch back to the front-end, then save the url in the firebase database.

https://dev.to/joypalumbo/uploading-images-to-cloudinary-in-react-native-using-cloudinary-s-api-37mo

