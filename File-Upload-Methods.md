# Supported Ways to Upload Files to SD Card

This project supports **three ways to upload files to an SD card**:

---

## 1. **Direct Upload via SD Card Adapter**
- Simply connect the SD card to your computer using an adapter and copy files directly.

---

## 2. **Upload via WiFi**
There are two options for uploading files wirelessly:

- **Access Point (AP) Mode:**  
  The device creates its own WiFi network. Connect to this network from your computer or mobile device to upload files.

- **Server Mode:**  
  The device connects to your existing WiFi network and acts as a server. You can access it using its IP address to upload files.

---
## Warnings to prevent erors

> Notice You must insert SD card to upload files in any aviable way.!!!

> Make sure that your file names not longer than 30 symbols!!!

> Make sure your file is not named using Cyrillic characters.If it is, you will see an error message!!!


---

## **Upload via (AP) Mode**

In **Access Point (AP) mode**, EclipseCardReader creates its own Wi-Fi hotspot.  
You can connect to this hotspot from your computer or smartphone to access the built-in web interface and upload files directly to the SD card.

---

### 1. **Go to WiFi Options in main menu**
![WiFi Options](https://github.com/user-attachments/assets/4d4b76bf-cca3-4939-8034-c22d95d56273)

---

### 2. **Select `File Upload` option**
Inside the `WiFi Options` menu, select the `File Upload` option.

![File Upload Option](https://github.com/user-attachments/assets/2cf63742-3c35-4178-b318-5847adeedb2a)

---

### 3. **Select `AP Upload` option**
Inside `WiFi Files Upload`, select the `AP Upload` option.

<img width="600" height="300" alt="AP upload" src="https://github.com/user-attachments/assets/9c4d1f3e-7eb2-4f7c-ac56-37fb11cba64c" />

---

### 4. **Connect to `EclipseCardReader AP`**

![SSID and Password](https://github.com/user-attachments/assets/e211652c-5f10-4667-8a2c-1151c3407ed1)

In aviable Networks with default `Eclipse SSID` you will see something like this

![0-02-01-bc27f31bd16e64b6cd948a777de46362dc44ccb306d4c74d1d0468343b9d6b97_2a0aa08fc3e51dd2](https://github.com/user-attachments/assets/9d28981f-0333-4af1-9973-9e827ab70587)

Connect to this network using `SSID` and `Pawsord` showing on the screen


Once connected, you will be automatically redirected to the file upload page.

> If the redirection does not happen, open your network details and select Manage Router.
> This will manually redirect you to the upload interface.


![0-02-01-36137efbdb7a65d5535b4a3f4cb71b089c6ed5f5c9e318fe5a80bf7f8de3c41b_f40d98f26aea4e2](https://github.com/user-attachments/assets/c89b8e4d-1755-4cd5-a3f2-b7952af06398)

> If you dont see `Manage Router Button` try to turn of Mobile Data or forget Network and try again

---

### 5. **Send files by upload page`**

After redirecting you will see this.
There simply drag file to upload

<img width="600" height="504" alt="Screenshot 2025-07-15 152804" src="https://github.com/user-attachments/assets/70134c39-45c4-480b-a106-c4eb8744dbba" />

---

![File iploading in progress](https://github.com/user-attachments/assets/034b4607-059a-4977-b4d0-7d1bade7d092)

> Do not turn off the device until you see a completion message both on the device and in your browser.

<img width="407" height="148" alt="Screenshot 2025-07-15 202700" src="https://github.com/user-attachments/assets/a2e430e0-5a33-49a2-b5d8-e3e67dff8ffb" />

![0-02-01-165a6731380c22feb8a834d76d39039565bf1c665e73c69e2ff760ddee88537a_3061ef50d4ec4453](https://github.com/user-attachments/assets/43bb5373-fdc7-4cc7-a7fb-f9e72f800f60)

You get this eror if something got wrong

![0-02-01-ed03203a357e13c30142a8bed25d2483c9a0cc9ea99e8d533dd0711eb512f80b_78de06b11a3b5082](https://github.com/user-attachments/assets/6486dfe2-7134-4dcb-a960-5450281e2f41)

---
## **Upload via Server Mode**

In **Upload via Server Mode**, EclipseCardReader connects to an existing WiFi and creates a local server for file uploading.
 

### 1. **Select `File Upload` option**
Inside the `WiFi Options` menu, select the `File Upload` option.

![File Upload Option](https://github.com/user-attachments/assets/2cf63742-3c35-4178-b318-5847adeedb2a)

---

### 3. **Select `WiFI Upload` option**
Inside `WiFi Files Upload`, select the `WiFi Upload` option.

<img width="600" height="300" alt="WiFi upload" src="https://github.com/user-attachments/assets/2fcaf3a2-959f-43d2-b762-faf153cee25e" />


---

### 4. **Open Upload page**
You will see this on EclipseCardReader

![0-02-01-8c74030246d698627de3195cca878693525f00d9005d866ee10f5c1a534514b4_4ed5585c51422617](https://github.com/user-attachments/assets/4d4a79d1-3016-4ae6-9a32-10f51259085c)

---
Open your browser and type `IP Server` displayed on EclipseCardReader

<img width="519" height="59" alt="Screenshot 2025-07-17 221822" src="https://github.com/user-attachments/assets/7bd2a76b-dfc5-4fd1-af5f-b078f3b677ef" />

---

### 5. **Send files by upload page`**

After redirecting you will see this.
There simply drag file to upload

<img width="600" height="504" alt="Screenshot 2025-07-15 152804" src="https://github.com/user-attachments/assets/70134c39-45c4-480b-a106-c4eb8744dbba" />

> Do not turn off the device until you see a completion message both on the device and in your browser.

<img width="407" height="148" alt="Screenshot 2025-07-15 202700" src="https://github.com/user-attachments/assets/a2e430e0-5a33-49a2-b5d8-e3e67dff8ffb" />

![0-02-01-165a6731380c22feb8a834d76d39039565bf1c665e73c69e2ff760ddee88537a_3061ef50d4ec4453](https://github.com/user-attachments/assets/43bb5373-fdc7-4cc7-a7fb-f9e72f800f60)

You get this eror if something got wrong

![0-02-01-ed03203a357e13c30142a8bed25d2483c9a0cc9ea99e8d533dd0711eb512f80b_78de06b11a3b5082](https://github.com/user-attachments/assets/6486dfe2-7134-4dcb-a960-5450281e2f41)

---





