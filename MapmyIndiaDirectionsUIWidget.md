![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)

# MapmyIndiaDirectionsUI for iOS

## [Introduction](#Introduction)

MapmyIndiaDirectionsUI SDK provides the UI components to quickly integrate MapmyIndiaDirections framework in iOS application.

This plugin SDK is available with beta version and under development.

## [Installation](#Installation)

This plugin can be installed using CocoaPods. It is available with name `MapmyIndiaDirectionsUI`.

### [Using CocoaPods](#Using-CocoaPods)

To install the MapmyIndiaDirectionsUI using CocoaPods:

Create a Podfile with the following specification:

```
pod 'MapmyIndiaDirectionsUI', '0.0.2'
```

Run `pod repo update && pod install` and open the resulting Xcode workspace.

#### [Dependencies](#Dependencies)

This library depends upon several MapmyIndia's own and third party libraries. All dependent libraries will be automatically installed using CocoaPods.

Below are list of dependcies which are required to run this SDK:

- [MapmyIndiaAPIKit](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki/REST-API-Kit)
- [MapmyIndiaMaps](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki)
- [MapmyIndiaUIWidgets](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki/MapmyIndiaUIWidgets)
- [MapmyIndiaDirections](https://github.com/MapmyIndia/mapmyindia-maps-vectorSDK-iOS/wiki/REST-API-Kit#Routing-API)
- [Polyline](https://github.com/raphaelmor/Polyline)(A third party library)

### [Version History](#Version-History)

| Version | Dated | Description |
| :---- | :---- | :---- |
| `0.0.2` | 26 Oct, 2020 | Initial version. |

## [Usage](#Usage)

The MapmyIndiaDirectionsUI makes it easy to integrate MapmyIndiaDirections SDK to your iOS application. It gives you all the tools you need to add Directions related UI components to your application.


### [MapmyIndiaDirectionsViewController](#MapmyIndiaDirectionsViewController)

`MapmyIndiaDirectionsViewController` is type of UIViewController which you can use to show screen for getting input from user to choose origin and destination and show routes after that.

```swift
let directionVC = MapmyIndiaDirectionsViewController(for: [MapmyIndiaDirectionsLocation]())
self.navigationController?.pushViewController(directionVC, animated: false)
```

As from above code you can see it requires an array of object type `MapmyIndiaDirectionsLocation`. It can be an blank array to launch screen without any chosen locations.

Also you can pass fixed locations and launch instnace of `MapmyIndiaDirectionsViewController`, as shown in below code:

```swift
var locationModels = [MapmyIndiaDirectionsLocation]()
let locationModel = MapmyIndiaDirectionsLocation(location: CLLocation(latitude: 28.5354, longitude: 77.2639), displayName: "Govindpuri", displayAddress: "", locationType: .suggestion)
        
let locationModel1 = MapmyIndiaDirectionsLocation(location: CLLocation(latitude: 26.5887, longitude: 85.5013), displayName: "Sitamarhi", displayAddress: "", locationType: .suggestion)
        
self.locationModels.append(locationModel)
self.locationModels.append(locationModel1)
let directionVC = MapmyIndiaDirectionsViewController(for: self.locationModels)
        
self.navigationController?.pushViewController(directionVC, animated: false)
```

`MapmyIndiaDirectionsViewController` is created using several UI components whose appearance can be changed according to user requirements. Some of them are listed as below:

- `MapmyIndiaDirectionsTopBannerView`
- `MapmyIndiaDirectionsBottomBannerView`

<br/><br/>For any queries and support, please contact: 

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite)

Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)
[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)
Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://www.mapmyindia.com/api/index.php#f_cont)
Need support? contact us!

![](https://www.mapmyindia.com/api/img/icons/blog.png)
[Blog](http://www.mapmyindia.com/blog/)
Read about the latest updates & customer stories

> © Copyright 2020. CE Info Systems Pvt. Ltd. All Rights Reserved. | [Terms & Conditions](http://www.mapmyindia.com/api/terms-&-conditions)
