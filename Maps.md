1. How to upload a Json Data File to Firebase Firestore 2021
2. Combining Stack, Tab & Drawer Navigations in React Native With React Navigation 5
3. Wxpo API reference https://docs.expo.dev/versions/latest/
4. image picker and picture function https://docs.expo.dev/tutorial/image-picker/
5. https://github.com/react-native-maps/react-native-maps

## **How To Get a User's Location**
### Reference: https://codewithmosh.com/courses/955852/lectures/17711041

```const [location, setLocation] = useState();

const getLocation = async () => {
const {granted} = await Location.requestPermissionsAsync();
// Location.requestForegroundPermissionsAsync or Location.requestBackgroundPermissionsAsync
if (!granted) return “Allow current location to see listings in your area.”
// const result = Location.getLastKnownPositionAsync();
// Location.getCurrentPositionAsync() is also an option
//  has two properties, coords and timestamp
const { coords: { latitude, longitude } } = await Location.getLastKnownPositionAsync();
setLocation({ latitude, longitude })
}
useEffect(() => {
	getLocation();
}, [])
```
### Reference: https://github.com/react-native-maps/react-native-maps
* Our MapView component should also be able to request the user's location through the showsUserLocation prop (must be set to true)

## **Directions, Geocoding API**
### References: 
https://github.com/marlove/react-native-geocoding
* A geocoding module that uses Google's Geocoding API to translate addresses into coordinates.