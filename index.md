# Privacy Policy — PrivacyShield AI

Effective date: 2026-12-29

Developer: PrivacyShield AI  
Support email: privacyshieldy@gmail.com  
App: PrivacyShield AI (`com.privacyshield.privacyshield_ai`)  
Version covered: 1.0.8+8

## Summary

PrivacyShield AI is a local-first room privacy inspection companion for
travellers, hotel guests, and people examining unfamiliar spaces. It helps you
follow a guided checklist, inspect camera and flashlight reflections, review
nearby Wi-Fi and Bluetooth observations, combine available tools in a Smart
Room Scan, attach photo evidence and notes, and export reports as PDF files.

The app has no user accounts, no cloud synchronization, no advertising, no
analytics, no crash reporting, and no paid services. We do not operate a server
that receives your scans, photos, or reports.

## Information processed on your device

- **Inspection reports and notes:** checklist choices, flagged areas, findings,
  descriptions, room labels, scan dates, durations, scanner coverage, sensor
  summaries (for example magnetic field statistics), radio observations you
  choose to include, and any verified external accessory reading you choose to
  include are saved in the app's private preferences on your device.
- **Photo evidence:** photo image files you explicitly capture are encrypted
  with AES-256-GCM before being stored in the app's private storage. The random
  encryption key is kept in Android secure storage backed by the Android
  Keystore. Photo descriptions and notes are not separately encrypted by the
  app; they are stored as part of the report metadata in app-private
  preferences.
- **Camera frames:** the camera is used for the live preview, flashlight
  comparisons, visual/reflection and low-light inspection, optional depth
  probing, and manual photo capture. Scanner frames are analyzed in memory and
  are not saved or transmitted. Only photos you explicitly capture are stored.
  The camera plugin's temporary capture file is deleted after the image is read
  where possible; if Android cannot delete it, a temporary copy may remain in
  the app's cache until Android clears the cache.
- **Magnetometer readings:** used in memory to show the current magnetic field
  and a short summary. Only the summary is saved if you save a report.
- **Radio observations:** Wi-Fi access-point observations, local service
  advertisements (SSDP and DNS-SD on a Wi-Fi network you confirm you are
  authorised to inspect), and Bluetooth Low Energy advertisements are shown on
  the device. Only observations you explicitly include in a report are saved
  locally.
- **External accessory discovery:** nearby Bluetooth LE advertisers and
  attached USB accessories are listed with discovery metadata. Discovery does
  not pair with, open, read, or write to an accessory. No verified accessory
  protocol is included in this build, so discovered accessories are marked
  Unsupported and no accessory measurements are invented.
- **Preferences and optional report lock:** theme choice is stored in
  app-private preferences. A salted PIN hash (if you enable report lock) and
  whether biometric unlock is enabled are stored in Android secure storage.
  Biometric verification is handled by Android's system prompt; the app never
  receives your fingerprint or face data.

## Collection, sharing, and tracking

- **We do not collect personal information.** The app contains no analytics,
  crash reporting, advertising SDKs, or tracking and does not transmit your
  reports, photos, scan results, identifiers, or usage data to us or third
  parties.
- **No automatic uploads:** no user data is uploaded. Local radio and network
  discovery sends standard discovery traffic (for example SSDP multicast or
  DNS-SD queries) only when you start the related scan. Files leave the app
  only when you explicitly export or share them.
- **User-initiated export:** when you request a PDF report, the app creates it
  locally, offers to save a copy to your Downloads folder (or app-specific
  storage on older Android versions), and prepares a temporary copy for the
  Android system share sheet. A file leaves the app only through the
  destination you select. The app does not upload files to a developer server.
  A recipient or service you choose handles its copy under its own privacy
  policy. The generated PDF, the copy saved to Downloads or app-specific
  storage, and the temporary share-sheet copy are not encrypted by the app and
  are not protected by the optional report lock. If you attach photos to a
  report, the generated PDF embeds a copy of those photos and any notes you
  choose to export.
- **No sale of data.** We do not sell or rent information.

## Permissions and why they are used

| Permission / capability | Why the app uses it |
| --- | --- |
| Camera | Live room preview, visual/reflection and low-light inspection, flashlight comparisons, manual photo evidence, and optional depth probing. Requested when you open a camera-based scanner, start a visual inspection, tap to allow camera access for photo evidence, or use Settings. |
| Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`) | Android requires location permission, and enabled Location services on affected versions, to return Wi-Fi scan results and, on Android 11 and below, Bluetooth advertisements. Requested only when you start those scans. The app does not use location for advertising or tracking. |
| Nearby devices / Bluetooth (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT` on Android 12+; legacy Bluetooth permissions on Android 11 and below) | Bluetooth LE advertisement discovery and external BLE detector discovery. Requested only when you start Bluetooth discovery. The app does not pair with or connect to discovered devices. |
| Wi-Fi and local network (`ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `ACCESS_NETWORK_STATE`, `ACCESS_LOCAL_NETWORK` on supported Android versions, `INTERNET`) | Reading Wi-Fi access-point observations and querying local services on the Wi-Fi network you confirm you are authorised to inspect. The `INTERNET` permission is used only for local network sockets and Wi-Fi state; the app does not send your data to an internet server. |
| USB host (optional hardware feature; no runtime permission) | Listing attached USB accessories and requesting Android USB permission only when you tap Connect for an accessory with a verified protocol adapter. No verified accessory protocol is included in this build, so no Connect control or USB permission request is currently available. |
| Biometrics (`USE_BIOMETRIC`, legacy `USE_FINGERPRINT`) | Optional biometric unlock of saved reports after you enable a report PIN and biometric unlock. |
| Sensors (no runtime permission) | Magnetometer readings for the Magnetic field scanner, Room Scanner, and Smart Room Scan. |

The app does not request microphone access and does not record audio or video.
No external-storage permission is requested: PDF export uses Android MediaStore
on Android 10+ and app-specific external storage on older versions.

## Retention, deletion, and your choices

- Reports, photo evidence, preferences, and optional lock settings remain on
  your device until you delete them or uninstall the app.
- Deleting a report from Scan history removes its metadata and attempts to
  delete its attached encrypted photo files. Removing an individual photo from
  the report viewer removes its metadata and attempts to delete its local file.
  Deletion is best effort: if Android cannot delete a file, the report or photo
  is still removed from the app, but an orphaned encrypted file may remain in
  app-private storage until the app's data is cleared or the app is uninstalled.
- Turning off or changing the optional PIN updates or removes only the lock
  settings; saved reports, photos, and preferences remain on the device.
  Clearing the app's storage in Android settings removes all local saved data,
  photos, preferences, and lock settings.
- Uninstalling the app removes its local app data. Temporary PDF copies are
  kept only to support the share sheet and may remain in the app's cache until
  the next export or until Android clears the app's cache; copies you save to
  Downloads or share elsewhere remain wherever you or the receiving app placed
  them.
- Android cloud backup and device-transfer backup are disabled for the app.

## Security

- Photo image files are encrypted at rest with AES-256-GCM using a random
  per-installation key kept in Android Keystore-backed secure storage. Tampered
  or corrupted files are reported as unavailable instead of being displayed.
  Report metadata (including photo descriptions and notes) is not encrypted by
  the app beyond the Android app sandbox.
- Optional report protection uses a salted PIN hash stored in Android secure
  storage and optionally an Android biometric prompt. The lock re-arms when
  you leave History or background the app. The report lock hides saved reports
  and photo evidence behind the unlock screen; it does not encrypt the report
  metadata stored in app-private preferences. Temporary and exported PDF copies
  are not encrypted by the app and are not protected by the report lock.
- The app uses Android's app sandbox and excludes its data from cloud backup
  and device transfer. No method of storage is completely secure. A 4–6 digit
  PIN is a convenience lock for local reports and does not replace a strong
  device screen lock or device encryption.

## Children's privacy

The app is intended for travellers and general users and is not directed to
children. We do not knowingly collect personal information from children; the
app does not collect personal information from any user.

## Limitations of the app

PrivacyShield AI provides inspection assistance. It cannot confirm that a room
is free of surveillance devices. Wireless activity and light reflections may
have ordinary causes. Offline recording devices may remain undetected. No scan
result guarantees that a room is free of hidden cameras, listening devices, or
other surveillance. External accessory readings are shown only when a
connected accessory with a verified protocol reports them; no verified
accessory protocol is included in this build.

## Changes to this policy

We may update this policy for new app versions. The effective date at the top
will change, and the updated policy will be made available with the app
listing. Material changes will be reflected in the app's release notes.

## Contact

Questions about this policy or the app's privacy practices can be sent to the
support email listed at the top of this policy.
