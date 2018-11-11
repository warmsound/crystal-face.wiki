# Crystal FAQ

## How do I customise the watch face?
Customisation is via the watch face's settings. These can be accessed either in the Garmin Connect mobile app, or in the Garmin Express desktop app. Please see these instructions from Garmin for more details:

https://support.garmin.com/faqSearch/en-US/faq/content/SPo0TFvhQO04O36Y5TYRh5

## I can't see a setting for changing between 12 and 24 hour mode, or from statute (feet) to metric (metres) units!
These settings can be changed on the watch itself; the watch face will pick up the new setting. The setting will be specific to the watch, but, for example, on vívoactive® 3, the settings are as follows:

* **12/24 hour mode**: Menu > Clocks > Time > Time Format
* **Statute/metric units**: Menu > Settings > System > Units

## I can't install the watch face. Garmin is asking me to update my software/firmware, but I'm already on the latest version!
This is a common problem with the Garmin system. Please try the following steps:

* Turn off bluetooth
* Restart the watch
* Restart the phone
* Turn bluetooth back on
* Re-attempt installation

## What is the move bar?
The move bar is a Garmin concept: it reminds you to keep moving. After one hour of inactivity, the first segment fills in. After each subsequent 15 minutes of inactivity, another segment fills in. Segments are completely cleared when you walk a short distance.

## Why do the seconds hide after a short time?
This is unfortunately a limitation of Connect IQ 1.x watches: they are only able to update the screen each second when in "high power" mode. Once in "low power" mode, the screen only updates once per minute, so it makes sense to hide the seconds, rather than to show a stuck, out-of-date number.

## How does the Time Zone City setting work?
On CIQ 2.x watches, you can type in a city name (case insensitive). Supported cities are listed [here](https://docs.google.com/spreadsheets/d/14qEA3kO2nj7_M9_8b6Y9KiBRk2hq5TIC5F3Y6BbpsKE/edit?usp=sharing). Where multiple cities of the same name exist, currently, the one with the largest population will be chosen. The watch will then request that city's time zone via the internet. Requests can only happen at intervals of 5 minutes. While waiting for a response, "..." will be shown on the watch face, beneath the city name. If the city is unrecognised, "???" will be shown. HTTP errors will be shown as e.g. "404 error". If you leave the city name empty, the usual goal meter values will be shown instead.

## Why does the Sunrise/Sunset data field show "gps?", and not a time?
The Sunrise/Sunset feature needs your GPS location. To make this available to Crystal, you will need to start recording an activity, and then return to the watch face. Once Crystal knows your location, it will save it so that you do not need to do this again, unless you change location significantly. Instead of starting a recording, some watches also allow you to save your current location: this will also provide your location to Crystal.

## Why does the Weather data field show "gps?" or "key?", and not the weather?
The Weather feature needs your GPS location, like Sunrise/Sunset: please see the answer above.

You will also need to sign up for a free API key from [OpenWeatherMap](https://openweathermap.org/). You will receive an e-mail containing the key, something like `d72271af214d870eb94fe8f9af450db3`. Copy and paste this key into the "OpenWeatherMap Key" box on Crystal's settings page.

## The Weather data field is wrong or out-of-date!
Even though Crystal checks the latest weather conditions from OpenWeatherMap every 30 minutes, OpenWeatherMap themselves may take up to 2 hours to update the weather, for Free accounts. This means that a "night" icon may be continue to be shown for a short while after sunrise, and a "day" icon for a short while after sunset.