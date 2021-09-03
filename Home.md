Windows Phone Head Tracking
===================


Based on the Android Implementation:

https://github.com/opentrack/opentrack/wiki/Smartphone-Headtracking

This uses OpenTrack UDP instead of FreePie UDP

----------


Requirements
-------------
- Windows Phone 8.1
- Way to mount the phone on your head

### Data Source Requirements ###

**Gyroscope**  
The phone has to have a built in Gyroscope for this data source to work. This is the default requirement for your phone.

Setup
-------------

### Install OpenTrack 

1. Start OpenTrack app
2. Set Tracker to `UDP sender` and set Port to 4242 (or any other port). Remember you may need to open this port up in your firewall.
3. Set Protocol to `freetrack 2.0`
4. Configure `Center` shortcut in `Keys` option
5. Configure Mappings based on the Data Source
  * Refer to the specific Data Source Wiki Page for mapping and other instructions
6. Click `Start`		

### Install Windows Phone App

1. Download Windows Phone App and install:
  - [Stable Version](http://www.windowsphone.com/en-us/store/app/opentrack-head-tracking/1c604f32-6d68-40ef-aa44-3163e30f547f)
		
2. Start the App and enter your machine Ip Adress, the OpenTrack UDP port and Refresh Rate
3. Select the Data Source you will use
  * Refer to Data Source wiki page for any additional instructions
4. Click `Start` to start broadcasting messages to OpenTrack

![opentrack headtracking](https://cloud.githubusercontent.com/assets/4406961/5425611/09179c42-82ed-11e4-8867-0d440c6d5d85.png)


### Mounting

Now its time to mount the device on your head.  The guide on the [original Android post](https://github.com/opentrack/opentrack/wiki/Smartphone-Headtracking) works well for mounting your phone. For any other devices refer to the specific wiki page. 