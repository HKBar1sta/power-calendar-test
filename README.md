# Power Calendar: test downloads

This repository holds test builds of Power Calendar, a calendar and task app for Android that is still being built. "Power Calendar" is a temporary name.

The files under **Releases** are debug builds for testing on one phone. They are not finished software:

- Each is named `power-calendar-debug-<version>.apk` and installs as "Power Calendar (debug)".
- They are signed with the Android build tools' debug key, not with a key of the app's own.
- The app asks for no permission and has no network access. What is entered stays on the phone, and is not carried over to a later signed app.
- A newer build can change how the app stores its entries; an older build cannot then be installed over it without clearing the app's entries.

There is no source code here.
