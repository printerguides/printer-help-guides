# Printer shows "Offline"

Your computer can't talk to the printer, so jobs sit in the queue and nothing prints. This usually comes down to power, the network, or Windows/macOS using the wrong printer entry.

!!! tip "Quick checks (fix most cases)"
    - [ ] The printer is on, not in an error state, and not showing a paper or ink warning.
    - [ ] Turn the printer **off**, wait 30 seconds, and turn it back **on**.
    - [ ] Restart your Wi-Fi router if other devices are also slow.
    - [ ] On a Wi-Fi printer, check its screen or print a **network configuration page** to confirm it's connected to the **same network** as your computer.

## Step 1: Restart everything in the right order

1. Turn off the printer.
2. Restart the router and wait until the internet is working again.
3. Turn on the printer and wait for it to reconnect to Wi-Fi (usually a steady Wi-Fi light).
4. Restart the computer.

## Step 2: Turn off "Use Printer Offline" (Windows)

1. Open **Settings → Bluetooth & devices → Printers & scanners**.
2. Select your printer, then **Open print queue**.
3. In the queue window, open the **Printer** menu and make sure **Use Printer Offline** is **not** ticked.
4. While you're there, choose **Printer → Cancel All Documents** to clear any stuck jobs.

## Step 3: Check you're using the right printer entry

Windows and macOS often add a printer more than once (for example "HP OfficeJet" and "HP OfficeJet (Copy 1)"). One may be online and the other offline.

=== "Windows"

    1. Go to **Settings → Bluetooth & devices → Printers & scanners**.
    2. Try printing a test page from each copy of your printer.
    3. Remove the copies that don't work: select the printer → **Remove**.

=== "macOS"

    1. Open **System Settings → Printers & Scanners**.
    2. Select the printer that won't work and click **−** (or **Remove Printer**).
    3. Click **Add Printer, Scanner or Fax…**, choose your printer and click **Add**.

## Step 4: Give the printer a fixed IP address (network printers)

If the printer goes offline every few days, the router may be giving it a new address.

1. Print a network configuration page from the printer's menu and note its **IP address**.
2. Log in to your router and set a **DHCP reservation** for the printer so it always gets the same address.
3. Remove and re-add the printer on your computer.

## Step 5: Restart the Print Spooler (Windows)

See [Print jobs stuck in queue](../printing/stuck-queue.md#restart-the-print-spooler-windows).

## Still offline?

- Connect with a USB cable to check whether the printer itself works.
- Download the latest driver and software from the [manufacturer's official site](../brands.md).
