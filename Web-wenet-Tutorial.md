Requirements
----
- Chrome, Edge or Chromium based browser with WebUSB support (has been tested on version 136)
  - Mobile phone support is limited to Android devides only, using Chrome.
- A high quality RTL-SDR with either a R820/828/860 tuner chip, e.g. the [RTLSDR v3/v4](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/) or Nooelec RTLSDRs.
- Any adaptors required to connect the RTLSDR to your system (e.g. for a mobile phone, a USB-C to USB adaptor)
- Appropriate antenna and pre-amplifer - see the main [Wenet RX Instructions for details](https://github.com/projecthorus/wenet/wiki/Wenet-RX-Instructions-(Linux-using-Docker)#12-antenna)

### Windows users
Windows users need to ensure that the WinUSB driver is installed for the RTL-SDR. This is automatically done by some software like SDR# - however can be manually configured if that software hasn't been used before.
1. Download [Zadig](https://zadig.akeo.ie)
2. Run Zadig as administrator
3. Under options make sure list all devices is checked
4. In the main dropdown select the RTL-SDR. This is usually listed as something like "Bulk-In, Interface (Interface 0)" or "RTL28328U"
5. Select "WinUSB" in the box below the device selection.
6. Select "Install driver", "Reinstall driver" or "Replace driver"

### Linux users
The DVB drivers may need to be added to modprobes disallow list to prevent loading. You can do this by adding `dvb_usb_rtl28xxu` to ` /etc/modprobe.d/blacklist.conf` then rebooting.

\[Optional\] Installing webwenet
----
Webwenet can be installed locally. Installing it locally will prevent any issues caused by internet outages or server outages. 

1. Goto [webwenet](https://wenet.sondehub.org/).
2. Click the install icon on the URL bar
    ![b6daaf0ec2d14d2aabe8d8c5fe7c4326](https://github.com/user-attachments/assets/ef343db0-e5a2-4ef8-ac02-b3df88e5cc04)
    **On Android Chrome** a prompt will show up on first load asking if you wish to install it - if this doesn't happen from the Chrome menu select "Add to home screen"

Note that the application name will show up as "webhorus" however Wenet will be configured by default in the settings. You can use the same application for both Horus and Wenet.

Configuring
---
1. Open up webwenet either by opening the application installed above, or by going to  [webwenet](https://wenet.sondehub.org/)
2. Click the "Config" button
   ![9480712463d74fc39791dbd93d4b1c03](https://github.com/user-attachments/assets/099112c5-d03b-439a-8489-739d85a2a68d)
3. Fill in a station upload name, your antenna details. Ensure that "RTL-SDR (Wenet)" is selected. Configure your location by clicking the target icon next to the Uploader Longitude / Latitude foxes (1). Once configured check the "Upload to SondeHub" and "Upload station position boxes." (2) 
   ![8931c3810155449298f691236421a97d](https://github.com/user-attachments/assets/6b8ab92c-e7d3-48d6-8da6-18441e978883)
4. Click the "RTL SDR Configuration" bar to reveal the RTL-SDR settings. Fill in the frequency (this is the centre frequency of the transmission. You should not need to apply an offset), PPM if your RTL-SDR requires correction, and if your using a the Bias-T power from the RTL-SDR select Enable Bias-T (only enable this if you are sure you need it!).
   ![d39fd46dbf034278812908cfa7a9ee4d](https://github.com/user-attachments/assets/c9d09bf0-f386-459d-a52c-e29fa0b23d23)
5. Click the start button.  
   ![eb5de657edcc497a8faf9821e9bfe1cc](https://github.com/user-attachments/assets/a71a5dff-e15b-4526-bd99-275ff167ac68)
6. A pop up will open asking to select your RTL-SDR. Select the SDR and click connect. 
   ![88d48d6b76184f518a6695a17a5ba5cb](https://github.com/user-attachments/assets/494afa58-15f5-4c88-8e81-7f2b0cb08272)
7. RTL-SDR gain can usually be left configured for AGC (all the way to the left). The dBFS meter should not read more than -5 dBFS. If it goes beyond -5 dBFS then the bar will turn red and you may have reception issues and you may need to manually configure the RTL-SDR gain value.
   ![942afcbe1bd84c07b5e3cc3dbe5e1cd8](https://github.com/user-attachments/assets/76dedcfc-3731-409f-a6e0-1785dff659c1)
8. You can then switch to the receive tab to see the data being received!
   ![a10f6c7b98674e6d9be464701bfdff72](https://github.com/user-attachments/assets/3168db55-76c5-4949-827f-f7901ecbd0dd)
   
Troubleshooting
---
![380fec1407f14c5d911210694aa1b718](https://github.com/user-attachments/assets/c88b18be-a452-499a-9b23-c5f4a582089e)

If you receive a "Can't keep up; Dropping samples" message it means that your computer or phone isn't fast enough to process the data. This might mean you need to close other apps or upgrade to faster computer or phone.

The decoders will still run however you'll only receive chunks of images and telemetry