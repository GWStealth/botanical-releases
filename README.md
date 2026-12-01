# botanical-releases

Plant Growing System (Botanical / ESP32-Grow-System).

This public repo holds **only the latest release numbers** in [`latest.json`](latest.json). There is no firmware and no
source code here.

When you open one of the screen's web pages (`/`, `/wifi-test`, `/update`) on a device with internet, the browser reads
`latest.json` and passes it to the screen. If a board runs an older release, its version turns **red** on the screen and
on the web pages. The update itself is still uploaded on `/update` (signed `.bfw` files from the package).

`latest.json`:

```json
{ "screen": "DEV-NOW-<n>", "main": "MAIN-NOW-<n>", "package": "<link to the latest package>" }
```

Updated with every release (`tools/latest_json.py` in the main repo).
