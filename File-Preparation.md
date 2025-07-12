# File Preparations

## Readable File Formats (No Preparation Needed) 👍

The following file formats are ready to read without any additional preparation.  
Just upload and use:

- `.txt`
- `.log`
- `.csv`
- `.ini`
- `.md`
- `.json`
- `.xml`
- `.yaml`
- `.yml`
- `.cfg`
- `.conf`
- `.lst`
- `.dat`
- `.gcode`
- `.h`
- `.c`
- `.py`
- `.cpp`

---

## File Formats That Require Preparation ⚠️

These formats are readable, but require some preparation for easy use:

- `.bin`
- `.XBM`

> These formats require additional steps and tools before they can be read correctly by EclipseCardReader.  
> Please check the instructions below for each format.

---

### Bin File Preparations

EclipseCardReader can read and display images in a specially prepared `.bin` format.  
To convert a JPEG, PNG, or any modern image format to a supported binary image:


1. **Open the Image Preraration tool:**  
   - Refer to the [Image2cpp](https://javl.github.io/image2cpp/).

2. **Choose your source image:**

<img width="1255" height="878" alt="Screenshot 2025-07-11 211358" src="https://github.com/user-attachments/assets/3ab66b20-a832-4e73-9afa-efca04524b51" />


> ⚠️Only 128x64 pixel images are supported!!!!.Other resolutions are not compatible.

---

3. **Make image Settings**

  You can see some settings for rendering image
<img width="936" height="428" alt="івівіфвфівфівфів" src="https://github.com/user-attachments/assets/2eaf2021-2fad-47fc-bdb4-2756cda58df4" />

> Especially pay your attention to `Dithering` and `Brightness` settings to bring the image to a perfect appearance.

---
Take a look at the examples below to see how different dithering types affect image rendering.

<img width="250" height="329" alt="sdwqwwewqeqweqweqwe" src="https://github.com/user-attachments/assets/af8b5c76-d365-4ecf-85ba-039aef7dd819" />


4. **Set Output image Settings**

<img width="1036" height="403" alt="Screenshot 2025-07-11 224157" src="https://github.com/user-attachments/assets/73e80694-e5cc-4cd6-92cd-84499ea3b0b8" />


> Make sure that you activate `Swap Bits in byte` and set draw mode to ` Horizontal- 1 bit per pixel`. Beacause EclipseCardReader working with `u8g2` graphic library.

---

5. **Downdload your bin image**

<img width="778" height="164" alt="Screenshot 2025-07-11 225430" src="https://github.com/user-attachments/assets/b206fe82-1363-42a7-a84c-e7a91ef73d3e" />

> Click at `Downdload as binary file (.bin)` and save it to your PC.

---
6. **Upload your image to EclipseCardReader**
   Your file is now ready to use — simply upload it to the device using one of the following methods:

   -  Upload directly to sd card
   -  Upload by WiFi



### XNB and XBM File Handling

A dedicated submenu will be added for working with XNB and XBM files.

- These formats may require conversion or extraction before they can be properly read.
- Please consult the EclipseCardReader documentation or the dedicated wiki pages for details on preparing these files.
- For step-by-step guidance, see:
  - [XNB Preparation Guide](link-to-xnb-guide)
  - [XBM Preparation Guide](link-to-xbm-guide)

---

> For more details and format-specific instructions, visit the [EclipseCardReader Wiki Home](link-to-wiki-home).
