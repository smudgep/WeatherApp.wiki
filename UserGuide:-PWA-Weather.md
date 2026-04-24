# Project Overview # 
Weather 2026 is a Progressive Web Application (PWA) built a the Front-End Web Development Project 2026. Developed using the Ionic 8 framework and Angular 20, the app provides a fluid experience for tracking weather conditions globally.
***
##  Key Features ## 
* Responsive Design: A fully responsive UI that adapts to mobile, tablet, and desktop environments (Windows/macOS).
* Automatic Geolocation to instantly fetch weather for the user's current physical coordinates.
* Automatic Geolocation to instantly fetch weather for the location the user enters.
* Conversion of weather temp between Celsius and Fahrenheit.
***
## Installation and Setup ## 

To run this project locally, ensure you have the Ionic CLI version 7.0 or above and Node.js installed.

**CLONE THE REPOSITORY**
> git clone https://github.com/smudgep/WeatherApp.git

**INSTALL DEPENDENCIES**
> npm install

**CHANGE DIRECTORY**
> cd weatherApp

**LAUNCH APP**
> ionic serve

The app will automatically open in your default web browser at http://localhost:8100.

***

## Technical Architechture ## 
* Standalone Components: All pages (HomePage, SettingsPage) are built as standalone components to improve build times and modularity.
* Services & Observables: The WeatherService manages all HTTP traffic using RxJS Observables, ensuring efficient data streaming and error handling.
* Chained API Logic: The search function utilizes a logic flow where the result of the Geocoding API is automatically "piped" into the Weather Forecast API call.

***

## Usage Instructions ## 
* **HOME SCREEN**: View current temperature, wind speed, and a 5-day forecast. Tap the Refresh icon in the header to update data via GPS.
* **SEARCHING**: Use the search bar at the top of the Home screen to type any city (e.g., "Dublin" or "Tokyo") The app will update once you stop typing.
* **SETTINGS**: Navigate to the Settings page to toggle between Celsius and Fahrenheit or to update the Developer Name displayed on the app.


