# Wiz Print Hub

Wiz Print Hub is the small program that lets **Wiz Register** print receipts, kitchen and bar tickets, and open the
cash drawer, on the restaurant's Wi-Fi printers. Run it on one device at the restaurant: the counter Android device,
or a Windows PC.

This repository holds only the apps to download. Every release carries the newest version of each app, so the links
below always give the latest one.

## Android: on the counter device

**Download:** https://github.com/walkken/wiz-print-hub/releases/latest/download/wiz-print-hub.apk

1. Open the link in Chrome on the device, then open the downloaded file and tap **Install**. Android asks you to allow
   installs from Chrome the first time.
2. Open **Wiz Print Hub** and tap **Start the hub**. Then tap **Allow notifications** and **Let it run in the
   background**.
3. Under **Test a printer**, type the printer's address (it's on the printer's self-test page) and tap
   **Print test page**.
4. In Wiz Register on the same device: **Menu → This device → Print hub address** = `http://127.0.0.1:9180`.

Needs Android 8 or newer. A new version installs over the old one and keeps its settings.

## Windows: on a PC at the restaurant

**Download:** https://github.com/walkken/wiz-print-hub/releases/latest/download/WizPrintHub-Setup.exe

1. Open the downloaded file and follow the installer. The installer isn't code-signed yet, so Windows may say it
   protected your PC: choose **More info**, then **Run anyway**.
2. Open **Wiz Print Hub** from the Start menu. Its page shows the address for Wiz Register and has a test print.
3. For a receipt printer plugged into the PC by USB, choose it on that page.
4. In Wiz Register on each device: **Menu → This device → Print hub address** = the address on that page.

Keep the PC on and don't let it sleep. The hub starts by itself when Windows starts.
