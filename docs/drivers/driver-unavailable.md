# "Driver is unavailable" (Windows)

Windows shows **Driver is unavailable** under your printer, so it can't print.

## Step 1: Run Windows Update

1. Open **Settings → Windows Update** and click **Check for updates**.
2. Open **Advanced options → Optional updates**. If you see a driver for your printer, install it.
3. Restart the computer.

## Step 2: Remove and re-add the printer

1. **Settings → Bluetooth & devices → Printers & scanners** → select the printer → **Remove**.
2. Click **Add device** and let Windows find the printer again.

## Step 3: Remove the old driver completely

1. Press ++win+r++, type `printui /s` and press ++enter++.
2. Open the **Drivers** tab, select your printer's driver and click **Remove… → Remove driver and driver package**.
3. Restart the computer.

## Step 4: Install the official driver

1. Go to your printer's page on the [manufacturer's official site](../brands.md).
2. Download the full driver for your version of Windows.
3. Run the installer and follow the steps.

!!! warning "Avoid 'driver updater' tools"
    Third-party driver updater programs often install the wrong driver, show ads or bundle unwanted software. Only download drivers from Windows Update or the manufacturer.
