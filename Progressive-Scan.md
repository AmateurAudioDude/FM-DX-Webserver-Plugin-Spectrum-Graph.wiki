## Progressive Scan

Spectrum Graph v1.5.0 introduces progressive scanning, where the graph fills in live as the scan sweeps across the band.

If your tuner connects to FM-DX Webserver through xdrd, progressive scanning needs a modified version of xdrd. The standard xdrd sends scan data in one burst, so the graph still appears all at once at the end.

To use progressive scanning with xdrd:

### 🪟 Windows

* Download the modified xdrd [here](https://github.com/AmateurAudioDude/xdrd/releases)

### 🐧 Linux

* Follow the guide [here](https://github.com/NoobishSVK/fm-dx-webserver/wiki/Linux-Installation#installation-of-xdrd), replacing the URL with ```https://github.com/AmateurAudioDude/xdrd.git```

### Rest of guide

* Start xdrd with your usual parameters, including the `-S` flag at the beginning. This makes it send scan data as each point is measured, just like a direct serial connection.  

* Enable `Progressive Scan` in the Spectrum Graph admin settings.

Without the modified xdrd, scanning works exactly as before, and the server log shows "Scan data arrived as single burst" when Progressive Scan is enabled. Direct (serial) connections need no changes.
