This project cleanup oem drivers from windows drivers storage.

**Usage:**

1. Upzip release archive
2. Run DriverStorageCleaner.exe as administrator
3. Enjoy!

**How it works:**

I use window utility pnputil.exe to find and remove oem drivers.

Target folder: %windir%\System32\DriverStore\FileRepository. 
This folder increase self size with windows/drivers updates.

In my case I reduce this folder size from 25GB to 1.4GB :)