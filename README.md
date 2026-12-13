# GasTrack

**A mobile app that helps drivers find the cheapest fuel nearby and keep track of what driving costs.**

Fuel prices vary a lot between stations a few kilometres apart, and drivers rarely compare them. GasTrack shows nearby stations on a map with current prices and lets you filter by distance, fuel type, brand and maximum price.

> Best Project Award, second-year annual project (IMMUNE Technology Institute, 2025).

*The code is private. It is available on request for hiring processes.*

## What it does

- Station map based on the user's location, with a configurable search radius.
- Prices per station for diesel, premium diesel, petrol 95 and petrol 98, next to the average price of the area.
- Filters for proximity, fuel type, brand and maximum price, saved between sessions.
- Account registration and login.
- Interface language selection.
- **Reads the car directly (OBD-II):** connects to a Bluetooth OBD-II adapter, sets it up and reads live engine data: fuel level, free space in the tank, speed, RPM and engine temperature. The raw hexadecimal answers from the car are converted into readable values (for example, the fuel level becomes a percentage).
- **Low-fuel alert in the background:** an Android background service keeps checking the fuel level and notifies the driver when it drops below the percentage they chose, so they can look for the cheapest station nearby.

## Results

- Best Project Award for the second-year annual project, IMMUNE Technology Institute, 2025.
- Working Android app, tested end to end in a real car (Hyundai Ioniq) with a Bluetooth OBD-II adapter.
- Live prices for every station in Spain, from the Spanish government's open fuel-price API (refreshed every 30 minutes).

## Architecture

```mermaid
flowchart LR
    User["Driver"] --> App["Mobile app<br/>React Native, TypeScript"]
    Car["Car OBD-II port<br/>Bluetooth adapter"] -- "Bluetooth LE" --> OBD["OBD-II module<br/>commands + hex decoding"]
    OBD --> App
    BG["Android background service<br/>low-fuel check"] --> OBD
    BG -- "notification" --> User
    App -- "stations in radius, login, user data" --> API["GasTrack REST API"]
    Gov[("Spanish government<br/>open fuel-price API<br/>every 30 min")] --> API
    App --> Maps["Map with colour-coded prices"]
```

| Part | Stack |
|---|---|
| Mobile app | TypeScript, React Native (Expo), NativeWind, Zustand, React Hook Form, secure token storage, push notifications |
| OBD-II module | Custom native Android module (Gradle) for Bluetooth LE and the background service, ELM327-style AT commands, OBD-II PIDs |
| First version | Native Android in Java (Android Studio), later rebuilt in React Native |
| Data | REST API over the Spanish government's open fuel-price data |

## Key technical decisions

1. **Read the car, not the user.** Instead of asking drivers to type how much fuel they have, the app reads the level straight from the car through OBD-II and turns the raw hexadecimal answer into a percentage.
2. **Alert in the background.** A native Android service keeps checking the tank while the app is closed and warns the driver below the threshold they choose, right when finding the cheapest station matters.
3. **Server-side radius search with pagination.** The app asks only for the stations around the user, so the map stays fast on mobile data.
4. **Price in context.** Each price is shown next to the area average and colour-coded on the map, so a good price is obvious at a glance.
5. **Rewrite from native Java to React Native, keeping native code for the hardware.** The first version was a native Android app in Java. It was rebuilt in React Native to move faster on the UI, and Bluetooth access and the background service were moved into a custom native Android module with its own Gradle setup.
6. **Android first.** The team tested on the cars and phones it had. The app was built and validated for Android; the iOS build was started but not finished.

## Known limitations

- OBD-II data was validated on one vehicle (Hyundai Ioniq). Other makes report some values differently, so the decoding would need testing per manufacturer.
- iOS was not completed.

## My role

Creator and project lead. I conceived the product, made the main decisions and split the work across the team.

## Roadmap to a product: small fleets

A version for small fleets (vans, delivery, trades):

- Fuel consumption per vehicle.
- Driving behaviour (harsh braking, acceleration, idling).
- A monthly report per vehicle and per driver.

## Access

The code is private; available on request for hiring processes. All rights reserved.

