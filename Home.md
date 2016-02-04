# Function

The BarcodeScannerAddonSettings is an addon for the [MyHealthAssistant](https://github.com/myHealthAssistant-tudarmstadt/myHealthHub). It has three features:

## 1. Create DB

This method extracts the data from [MyHealthAssistant/MyHealthHub](https://github.com/myHealthAssistant-tudarmstadt/myHealthHub) and creates two .csv Database. One for the beverages and one for the surveys. The files are located in the DCIM/BarcodeScannerAddon folder.

## 2. Reset

To reset the [BarcodeScannerAddon](https://github.com/kleinl/BarcodeScannerAddon) data (ID and Survey run time) this method opens the [BarcodeScannerAddon](https://github.com/kleinl/BarcodeScannerAddon) and provides the opportunity to reset it.

## 3. Send DB via Email

This method opens a new Email with the two databases attached. The receiver e-mail is empty by standard.