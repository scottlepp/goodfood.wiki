# Barcode scanning

## PWA
Scanning is supported running as a progressive web app (no installation required)
* can open app from link (one time) and add to home screen on device
* may have limitations to ios and older device support
  * uses https://developer.mozilla.org/en-US/docs/Web/API/Navigator/mediaDevices
  * currently not supported on Safari
* scanning results may not be as consistent as the hybrid (needs further testing)

## Hybrid App
Scanning is supported running as a hybrid app (using cordova plugin)
* installed on the device
* consistent results
* better support and user experience for ios and older devices