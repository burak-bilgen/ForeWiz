# ForeWiz

<img src="ForeWiz/Assets.xcassets/AppIcon.appiconset/256.png" width="96" alt="ForeWiz icon">

An iOS app that turns WeatherKit forecasts into practical suggestions: when to head out, what to wear and which route has the better weather.

## Features

- Hour-by-hour scoring for outdoor activities
- Clothing suggestions and risk warnings (heat, UV, rain, wind, storm, cold)
- Weather-related comfort estimates, such as sleep or joint discomfort. These are heuristics, not medical advice.
- WizPath: MapKit routes with weather along the way and departure-time comparison
- Widgets, Live Activity and Siri shortcuts
- English and Turkish

## Structure

| Path | Contents |
|---|---|
| `ForeWiz/` | App: domain logic, data and SwiftUI presentation |
| `Packages/WizPathKit` | Route planning package |
| `ForeWizWidgets/`, `ForeWizLiveActivity/` | Extensions |
| `ForeWizTests/`, `ForeWizUITests/` | Tests |

Scoring and planning logic is kept separate from the interface so it can be tested directly.

## Running it

Requires iOS 17 or later and an Apple Developer account with the WeatherKit capability. Open `ForeWiz.xcodeproj`, set your team, then run.

## License

[MIT](LICENSE)
