# Google Map Location Tracker

A Flutter application for tracking real-time user location on Google Maps with polylines and markers.

## Features
- Real-time location tracking using the `location` package
- Google Maps integration with interactive markers and route polyline drawing
- Current location centering with camera animation
- Permission handling and location service status check

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/motabbir006/Location_Tracker-Google-Maps-.git
   ```

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Configure Google Maps API Key**:
   - Add your Google Maps API key in `android/app/src/main/AndroidManifest.xml` under `<meta-data android:name="com.google.android.geo.API_KEY" android:value="YOUR_API_KEY"/>`.

4. **Run the application**:
   ```bash
   flutter run
   ```

