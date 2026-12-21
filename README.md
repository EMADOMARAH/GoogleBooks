# Google Books by topic

Browse books about cars and food in two Android tabs.

## Screen previews

Static previews rendered from the Android XML layouts. Runtime content and custom controls may differ.

| [Splash](app/src/main/res/layout/activity_splash_screen.xml) |
| :---: |
| <img src="docs/screens/activity_splash_screen.png" width="235" alt="Splash"> |

## How it works

Each fragment supplies a topic query to Google Books. The network utility reads JSON over HttpURLConnection. RecyclerView rows show the title and author, with Picasso loading available thumbnails.

**Android / Java** · [CarsFragment.java](app/src/main/java/com/example/googlebooks/CarsFragment.java) · [FoodFragment.java](app/src/main/java/com/example/googlebooks/FoodFragment.java) · [Utiles.java](app/src/main/java/com/example/googlebooks/Utiles.java)

## Run locally

Open the repository root in Android Studio. Install Android SDK Platform 29 for the [app module](app/build.gradle), sync with the included Gradle wrapper and run `app` on a device or emulator running API 19 or later.

## Try it

Open each tab with network access and compare results. Inspect a book with no thumbnail to see how the row handles missing artwork.
