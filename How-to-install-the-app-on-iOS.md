
👀 This guide applies to both jailbroken and non-jailbroken iPhone/iPad devices.

### **Non-jailbroken iOS devices:** 
Since the app is NOT available on the Apple App Store yet, You can sideload it with one of these two ways:

 1. Using AltStore (or SideStore or Feather or any other AltStore alternative): This is basically a straightforward replacement to Apple's app store. I will this one explain below. Takes about 15 minutes. This method is great if you want to install the app NOW.

 2. [Diawi](https://www.diawi.com/): This allows the app to be installed directly to your iPhone by simpling scanning a QR Code. But there is a catch! You need to send me your device's UDID so I can green-flag your device inside the ipa to allow it to be installed. More about this is also explained below. This method is great if you can wait until I add your device to the ipa file (because your device has to be registered inside the ipa file).

### **Jailbroken iOS devices:** 
Just sideload the `.ipa` file (attached to every release). Much easier.

## 📲 Non-Jailbroken Devices - AltStore Method

### ⚠ Prerequisites
- Your iPhone/iPad.
- Your PC (macOS or Windows) and a USB cable to connect your iPhone/iPad to your PC.
- An internet connection

### 1. Install AltStore to Your iPhone
Follow the official guides (they're very clear):
- **Windows:** [AltStore Windows Installation](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows)
- **macOS:** [AltStore macOS Installation](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)

When you download and open AltServer, choose your iPhone/iPad device. It will install `AltStore` to it.
You don't need to do anything from your PC anymore once AltStore is installed to your iPhone/iPad. However, the AltServer has to be running (later) when the app is about to be installed, and it has to be connected to the internet. The `AltServer` simply does everything behind the scenes. Also, every 7 days or so, the app has to be "renewed" (AltServer will take care of that). So make sure your PC is running and connected to the internet every 7 days or so.

### 2. Add 'Syncplay for iOS' Source to AltStore
- Open AltStore on your device
- Go to `Sources` tab
- Paste this URL:
```
https://raw.githubusercontent.com/yuroyami/syncplay-mobile/refs/heads/master/altstore_yuroyami.json
```
- Open the source and install Syncplay
- You may see a Patreon prompt—don't worry, installation is completely free :)
- Congrats. Now you got Syncplay for iOS!

If you want to do the above quickly, click on this button:
<p align="left" style="display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; align-items: start;">
  <a href="https://celloserenity.github.io/altdirect/?url=https://raw.githubusercontent.com/yuroyami/syncplay-mobile/refs/heads/master/altstore_yuroyami.json&exclude=livecontainer,feather" target="_blank" style="display: flex; align-items: left; gap: 5px;">
    <img src="https://github.com/CelloSerenity/altdirect/blob/main/assets/png/AltSource_Blue.png?raw=true" alt="Add AltSource" width="150">
  </a>
</p>

## 📲  Non-Jailbroken Devices - AltStore alternatives

### ⚠ Prerequisites
- Your iPhone/iPad.
- Your PC (macOS or Windows) and a USB cable to connect your iPhone/iPad to your PC.
- An internet connection

### So what are the alternatives ?
AltStore is not the only sideloader that exists. There exists **many** different ways to do it. The most common alternatives are:

1. [SideStore](https://sidestore.io/): This is basically the same as AltStore. The only difference being that it's **slightly** smarter. AltStore requires that you keep the AltServer running every 7 days or so, to prevent the app from expiring on your iPhone device. SideStore bypasses this so you only need to do the initial setup with the PC and everything.

* Similarties with AltStore: Needs PC, USB Cable and server setup. Uses AltSources to install the apps to your device.
* Differences with AltStore: App doesn't expire after 7 days. It will be installed permanently.

2. [LiveContainer](https://github.com/LiveContainer/LiveContainer): This is basically a "sandbox" app that runs iOS apps WITHOUT INSTALLING them. Basically the same concept as a Virtual Machine. I am not sure about the trade-offs and pros and cons, but it does sound like a reliable solution. The funny part is that you need to install LiveContainer app via Altstore in order to use it because it doesn't exist on the Apple store either. This beats the whole purpose of skipping the AltStore method. But you might need it to run other iOS apps in the future. 

3. [Feather](https://www.feather-ios.com): This is not an alternative store. I'm not sure how it exactly works so please check it out by yourself.

## 📲  Non-Jailbroken Devices - Diawi method

### ⚠ Prerequisites
- Your iPhone/iPad. Yep, you don't need a PC.
- Your iOS device's UDID (it's a small text that identifies to your iPhone)
- An internet connection

Diawi is supposed to make sideloading iOS apps as easy as scanning a QR code by your iPhone. But it will only work **if your device's UDID is already included in the app file**.


### If you haven't sent me your iOS UDID before: 
1. [Get your iOS device's UDID](https://udid.tech) (with Safari browser on your iPhone/iPad). The website explains the simple steps to doing it. It will basically download a profile to your phone (which you have to go to Settings to install). Once the profile is installed, you go back to the same [website](https://udid.tech) so it checks your UDID and gives it to you.
2. Send the UDID to me via email at: evongintoki@gmail.com. The title of the email can be something like "Register my iOS UDID for Syncplay Mobile"
3. I will reply to you with an email that your UDID is succesfully added to the ipa file. Once I confirm your UDID has been added, you can come here and scan the updated QR code. In summary, just give me your UDID and wait for my email confirmation.

### If you sent me your UDID before and I confirmed that I added it: Just scan this.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/f8507443-924b-48d2-9c46-d6c9c969723e" />

You will be taken to a webpage that explains everything by simply scanning the QR code by your iPhone.


### What happens if you just scan the QR code without sending me your UDID ?

The installation will just fail. Your device needs to be identified properly using the UDID which is only possible if I manually add your UDID to the ipa file represented by the QRCode.

## 📲  Jailbroken Devices

### ⚠ Prerequisites
- Your iPhone/iPad.
- An internet connection

### Installation
- Download the latest `.ipa` file from the GitHub releases page
- Install using your preferred method (Filza, AppSync Unified, etc.)
- Done. No expiration, no computer needed.

---

That's it 🎉. You have sideloaded Syncplay to your iOS just like those with Android do it! Please post your questions in the [discussions](https://github.com/yuroyami/syncplay-mobile/discussions) section.