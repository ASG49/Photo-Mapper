# Photo-Mapper

HTML app to plot GPX tracks and photos with geolocation EXIF data on an interactive map.

**Live app:** https://asg49.github.io/Photo-Mapper/

Everything runs in your browser. Your photos are read locally and are never uploaded anywhere.

## Features

- Load a GPX track and display it on the map
- Load photos or a whole folder and plot them using the GPS coordinates stored in their EXIF data
- Filter by date: set a **From** and/or **To** date and only photos taken in that range are plotted
- Photos are numbered oldest first, so the marker numbers follow the order in which they were taken
- Click a marker to open the photo in a viewer, with Prev / Next buttons, the filename, and the photo's EXIF description (if it has one)
- Draggable photo list panel, so it never has to cover the map area you care about
- Several base maps, including OpenStreetMap and OpenTopoMap
- Large folders are handled efficiently: only the start of each file is read, and camera-style filenames that begin with a date (for example `PXL_20230422_192544390.jpg`) are pre-filtered without opening the file

## Usage

1. Open the live app (link above).
2. **Load GPX** (optional): choose a `.gpx` file to show a track.
3. Optionally set **From** and **To** dates.
4. **Load Photos**: select one or more photos, or **Load Folder**: select a folder (desktop Chrome or Edge).
5. Click a marker or a name in the photo list to view the photo. **Clear Photos** removes all photo markers.

The status line under the buttons shows progress and, if some photos did not get a marker, why (no GPS data, outside the date range, unreadable EXIF).

## Using your Google Photos library

Google does not offer a way for web apps to read the location of photos in Google Photos. The Google Photos Picker API returns no GPS data, and downloads from the Google Photos web interface have the location removed. The reliable route is:

1. Go to [Google Takeout](https://takeout.google.com/), select only **Google Photos**, and export (.zip, 50 GB parts).
2. Unzip the parts to a folder, for example on a large USB drive. This is also a handy backup of your library.
3. In Photo-Mapper, click **Load Folder**, choose that folder, set a date range, and the matching photos are plotted.

Keep the `.json` files that Takeout creates next to each photo. They hold the changes you made in Google Photos (edited dates, descriptions and so on).

## Limitations

- Only **JPEG and TIFF** files are read. HEIC, PNG and video files are skipped.
- **Load Folder** needs desktop Chrome or Edge. Android Chrome does not support choosing a folder. The app is designed for use on a computer.
- **Android phones:** Android removes the location from stored photos before a web page can read them, so photos chosen from the phone's storage get no marker. Photos taken live through the camera prompt keep their GPS. For stored photos, use a computer.
- The photo's own EXIF data is used. Dates or locations edited in Google Photos are kept in Takeout's `.json` files, which the app does not read, so the date filter uses the original camera date.
- Photos without a capture date in EXIF fall back to the file's modified date.

## Files

- `index.html` redirects to the current version of the app
- `Photo-Mapper_X.Y.html` is the app itself, a single self-contained file (Leaflet and exif-js are loaded from a CDN)
- `LICENSE` is the MIT license

## Author

Tony Gozdz (ASG49)

## License

MIT License. See the [LICENSE](LICENSE) file.
