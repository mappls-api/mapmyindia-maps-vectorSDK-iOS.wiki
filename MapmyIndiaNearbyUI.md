![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

# MapmyIndiaNearbyUI for iOS

## [Introduction](#Introduction)

The MapmyIndiaNearbyUI makes it easy to integrate a plugin/widget with your iOS application. The Nearby Search plugin  provided as a means to enable radially search for Nearby Places on MapmyIndia Maps.

The plugin offers the following basic functionalities:

- Ability to search for nearby places directly with MapmyIndia Maps visual interface.

- A single method to initiate nearby search across all categories of places available on MapmyIndia.

- Ability to get information from MapmyIndia Place Search plugin through a callback


<br> This can be done by following simple steps.

## Step 1 :-  [Installation](#Installation)


This plugin can be installed using CocoaPods. It is available with the name `MapmyIndiaNearbyUI`.

### [Using CocoaPods](#Using-CocoaPods)

Create a Podfile with the following specification:

```
pod 'MapmyIndiaNearbyUI', '0.1.0'
```

Run `pod repo update && pod install` and open the resulting Xcode workspace.

### [Version History](#Version-History)

| Version | Dated | Description |
| :---- | :---- | :---- |
| `0.1.0` | 5 Apr 2021 | Initial version release with a NearbyUI widget.|

<br>

#### [Dependencies](#Dependencies)

This library depends upon several MapmyIndia's own libraries. All dependent libraries will be automatically installed using CocoaPods.

Below are list of dependcies which are required to run this SDK:

- [MapmyIndiaAPIKit](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki/REST-API-Kit)
- [MapmyIndiaMaps](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki)
- [MapmyIndiaUIWidgets](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki/MapmyIndiaUIWidgets)


## Step 2 :-  [Launching with default configuration](#Launching-with-default-configuration)


### [MapmyIndiaNearbyCategoriesViewController](#MapmyIndiaNearbyCategoriesViewController)

`MapmyIndiaNearbyCategoriesViewController` is type of UIViewController which is entry ViewController for MapmyIndiaNearbyUI SDK. 

```swift
let nearbyUI = MapmyIndiaNearbyCategoriesViewController()
self.navigationController?.pushViewController(nearbyUI, animated: false)
```
Thats all' you are now ready with the MapmyIndiaNearbyUI plugin within your app.
![](https://mmi-api-team.s3.amazonaws.com/moveSDK/ios/resources/MapmyIndiaNearbyUI/MapmyIndiaNearbyUI.gif)
### [MapmyIndiaNearbyCategoriesViewControllerDelegate](#MapmyIndiaNearbyCategoriesViewControllerDelegate)

It is a protocol class that will be used for callback methods as shown below:


### Call Back Handler
``` swift
    /// A delegate method will be called when the nearby icon is taped on the map. It will return a nearby response for the taped icon.
    /// - Parameter place: A concrete subclass of `MapmyIndiaSuggestion` to represent suggestedLocations object in results of  requests.
   
    func didSelectNearbyIcon(place: MapmyIndiaAtlasSuggestion)
 ```

 ``` swift
    /// A delegate method will be called when the nearby result in ListView is taped. It will return a nearby response for the taped item.
    /// - Parameter place: A concrete subclass of `MapmyIndiaSuggestion` to represent suggestedLocations object in results of  requests.
   
    func didSelectNearbySuggestionFromTable(place: MapmyIndiaAtlasSuggestion)
 ```

``` swift
    /// A delegate meathod which will be called when  click next button in `MapmyIndiaNearbyCategoriesViewController` class
    /// - Parameters:
    ///   - refLocation: It is location selected from place picker  or your current location or location provied by usedr as refLocation.
    ///   - selectedCategories: It is the array of `MapmyIndiaNearbyCategories` items selected from the categories
    ///   - error: This will show an error message in case of any failer in `MapmyIndiaNearbyCategoriesViewController` class on next button clicked.
   
    func didNextButtonClicked(refLocation: String?, selectedCategories: [MapmyIndiaNearbyCategories]?, error: String? )
 ```

 ``` swift   
    /// A delegate which will give the result of nearby for the given refLocation.
    /// - Parameters:
    ///   - result: It is the result of nearby api which is of type `NearbyResult`
    ///   - error: It is a error of type `NSError`. This will show error if  nearby api will be failed.

    func didRequestNearbyResult(result : NearbyResult?, error: NSError?)
 ```

For advance options [click here](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki/MapmyIndiaNearbyUIDetails)