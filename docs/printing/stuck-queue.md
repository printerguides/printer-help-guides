# Print jobs stuck in the queue

A document shows "Printing" or "Error" in the queue and nothing else will print behind it.

!!! tip "Quick checks"
    - [ ] The printer is on and isn't showing an error (paper, jam, ink, open door).
    - [ ] The printer isn't [offline](../connection/printer-offline.md).

## Step 1: Cancel the jobs

=== "Windows"

    1. **Settings → Bluetooth & devices → Printers & scanners** → select your printer → **Open print queue**.
    2. Choose **Printer → Cancel All Documents** and confirm.

=== "macOS"

    1. **System Settings → Printers & Scanners** → select the printer → **Printer Queue…**
    2. Select each job and click the **×** to delete it.

If the jobs won't disappear, continue to Step 2.

## Restart the Print Spooler (Windows)

The Print Spooler is the Windows service that handles print jobs. Restarting it and clearing its folder removes jobs that are stuck for good.

1. Press ++win+r++, type `services.msc` and press ++enter++.
2. Find **Print Spooler**, right-click it and choose **Stop**.
3. Press ++win+r++ again, paste the path below and press ++enter++. Click **Continue** if Windows asks for permission.

    ```
    %windir%\System32\spool\PRINTERS
    ```

4. Delete **everything inside** this folder. Don't delete the folder itself.
5. Go back to **Services**, right-click **Print Spooler** and choose **Start**.
6. Print a test page.

## Reset the printing system (macOS)

This is a last resort: it removes **all** printers from the Mac, and you'll need to add them again.

1. Open **System Settings → Printers & Scanners**.
2. Control-click (right-click) in the printer list and choose **Reset printing system…**
3. Add your printer again.

## Still stuck?

- Turn the printer off and on.
- Reinstall the driver from the [manufacturer's official site](../brands.md).
