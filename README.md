# iOS Google Maps Repository

One Swift file that gets the driving distance and travel time between two coordinates from the Google Maps web services. It has no third-party dependencies.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![Google Maps](https://img.shields.io/badge/Google%20Maps-Directions%20%7C%20Distance%20Matrix-4285F4)

## Usage

```swift
let cairo = CLLocationCoordinate2D(latitude: 30.0444, longitude: 31.2357)
let giza = CLLocationCoordinate2D(latitude: 29.9870, longitude: 31.2118)

GoogleMapsRepository.getDistance(from: cairo, to: giza) { result in
    switch result {
    case .success(let distance): print(distance)
    case .failure(let message): print(message)
    }
}

GoogleMapsRepository.getTime(from: cairo, to: giza) { result in
    if case .success(let time) = result { print(time) }
}
```

Completions run on a background thread, so switch to the main thread before updating the UI.

| Method | Google API | Result |
| --- | --- | --- |
| `getDistance` | Directions | Distance as text |
| `getTime` | Distance Matrix | Travel time as text |

## Setup

1. Copy `GoogleMapsRepository.swift` into your project.
2. In the Google Cloud console, create an API key and enable both APIs.
3. Provide the key as `Constants.googleAPIKey`:

```swift
enum Constants {
    static let googleAPIKey = ProcessInfo.processInfo.environment["GOOGLE_API_KEY"] ?? ""
}
```

## Protect your key

Never commit the key, and limit it to these two APIs with a usage quota. Anything shipped inside an app can be extracted, so for production call Google from your own server and let the app talk to that server.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
