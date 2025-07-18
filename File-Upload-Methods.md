# Supported Ways to Upload Files to SD Card

This project supports **three methods** to upload files to an SD card:

---

## 1. **Direct Upload via SD Card Adapter**
Simply connect the SD card to your computer using an adapter and copy files directly.

---

## 2. **Upload via Wi-Fi**

There are two options for uploading files wirelessly:

- **Access Point (AP) Mode**  
  The device creates its own Wi-Fi network. Connect to this network and upload files via the web interface.

- **Server Mode**  
  The device connects to your home Wi-Fi and acts as a file upload server (via IP address).

---

## ⚠️ Important Warnings to Prevent Errors

>  **Insert an SD card** before uploading files using any method.  
>  **File names must be under 30 characters.**  
>  **Do not use Cyrillic characters** in file names. If used, you will see an error message.

---

##  Upload via Access Point (AP) Mode

In **Access Point mode**, the EclipseCardReader creates its own Wi-Fi hotspot.

---

### 1. Open `WiFi Options` in the main menu  
![WiFi Options](https://github.com/user-attachments/assets/4d4b76bf-cca3-4939-8034-c22d95d56273)

---

### 2. Select `File Upload`  
![File Upload Option](https://github.com/user-attachments/assets/2cf63742-3c35-4178-b318-5847adeedb2a)

---

### 3. Choose `AP Upload`  
<img width="600" height="300" alt="AP upload" src="https://github.com/user-attachments/assets/9c4d1f3e-7eb2-4f7c-ac56-37fb11cba64c" />

---

### 4. Connect to `EclipseCardReader AP`

![SSID and Password](https://github.com/user-attachments/assets/e211652c-5f10-4667-8a2c-1151c3407ed1)

Look for the network with the default SSID:

![Available Networks](https://github.com/user-attachments/assets/9d28981f-0333-4af1-9973-9e827ab70587)

Use the SSID and password displayed on your device.

> Once connected, you should be redirected automatically to the upload page.  
> If redirection fails, go to **network settings** and select **Manage Router** to open the upload page.

![Manage Router](https://github.com/user-attachments/assets/c89b8e4d-1755-4cd5-a3f2-b7952af06398)

>  If `Manage Router` is not visible, disable mobile data or forget and reconnect to the network.

---

### 5. Upload Files via Web Interface

Once redirected, you'll see the upload page:  
Simply drag and drop your file.

<img width="600" height="504" alt="Upload Page" src="https://github.com/user-attachments/assets/70134c39-45c4-480b-a106-c4eb8744dbba" />

---

Uploading in progress:

![Uploading Progress](https://github.com/user-attachments/assets/034b4607-059a-4977-b4d0-7d1bade7d092)

✅ Wait for confirmation on **both** the device and browser:

<img width="407" height="148" alt="Upload Done" src="https://github.com/user-attachments/assets/a2e430e0-5a33-49a2-b5d8-e3e67dff8ffb" />

![Upload Succefully](https://github.com/user-attachments/assets/43bb5373-fdc7-4cc7-a7fb-f9e72f800f60)

---

If something goes wrong:


![Error Example](https://github.com/user-attachments/assets/6486dfe2-7134-4dcb-a960-5450281e2f41)

---

##  Upload via Server Mode

In this mode, the device joins your local Wi-Fi and displays an IP address for browser upload.

---

### 1. Select `File Upload` from `WiFi Options`  
![File Upload Option](https://github.com/user-attachments/assets/2cf63742-3c35-4178-b318-5847adeedb2a)

---

### 2. Select `WiFi Upload`  
<img width="600" height="300" alt="WiFi upload" src="https://github.com/user-attachments/assets/2fcaf3a2-959f-43d2-b762-faf153cee25e" />

---

### 3. Note the Displayed IP Address  
This will appear on the device screen:

![Device IP](https://github.com/user-attachments/assets/4d4a79d1-3016-4ae6-9a32-10f51259085c)

Open your browser and enter the IP address shown:

<img width="519" height="59" alt="IP Input" src="https://github.com/user-attachments/assets/7bd2a76b-dfc5-4fd1-af5f-b078f3b677ef" />

---

### 4. Upload via Web Interface

You will see this page. Drag and drop your file:

<img width="600" height="504" alt="Upload Page" src="https://github.com/user-attachments/assets/70134c39-45c4-480b-a106-c4eb8744dbba" />

✅ Wait for both device and browser to show success:

<img width="407" height="148" alt="Upload Done" src="https://github.com/user-attachments/assets/a2e430e0-5a33-49a2-b5d8-e3e67dff8ffb" />


![Upload Succesfully](https://github.com/user-attachments/assets/43bb5373-fdc7-4cc7-a7fb-f9e72f800f60)
---

❌ If there's an issue:

![Error Example](https://github.com/user-attachments/assets/6486dfe2-7134-4dcb-a960-5450281e2f41)

---

## Where can I find Uploaded Files?

You can find it by path `/Uploads`

![0-02-01-988d153b3c85f665c591a924c872b4cca4c9ba39d4aeb42bd18a046267cfb072_bf2ddabc09ea7f22](https://github.com/user-attachments/assets/9e967260-db04-4bce-81b9-84ded98a47ff)



