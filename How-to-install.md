## Technology requirements
- Android 4.2 and above.
- Internet connection **not required** to census, sample, survey or aggregate
data.
- Internet connection **required** to transfer data to a central server based on
ODK Aggregate.
- Spreadsheets to design questionnaires.
- ODK 2.0 suite of tools to convert questionnaires to XForms.

## Before installing EpiSample
EpiSample allows enumerators to easily select a specific geographic region from
a list of hundreds or even thousands of place names by traversing through a hierarchical list that starts from the highest geographic level (for example,
Province) to the lowest level (for example, "EA" or Enumeration Area).

The list of regions is formatted to match how ODK Collect implements secondary
instance definitions through [Cascading Selects](https://opendatakit.org/help/form-design/cascading-selects/). So if you
used such a list in previous ODK Collect surveys, the same list can be re-used
for EpiSample.

Geographic regions are defined in a CSV file called config.csv that must be
located in the following folder in the Android device (internal storage or
sdcard):
```
/episample/survey/metadata/placeName/config.csv
```
The config.csv file must contain a geographic hierarchy as follows:

| Hierarchy Name | Hierarchy ID | Area Name  | Hierarchy ID Nesting Reference |
|----------------|--------------|------------|--------------------------------|
| Province       | 1            | Province 1 |                                |
| Province	     | 2	          | Province 2 |                                |
| Province	     | 3	          | Province 3 |                                |
| District	     | 1	          | District 1 |	1                             |
| District	     | 2	          | District 2 |	1                             |
| District       | 3	          | District 3 |	2                             |
| District       | 4	          | District 4 |	2                             |
| District       | 5            |	District 5 |	3                             |
| Chiefdom       | 1            |	Chiefdom 1 |	1                             |
| Chiefdom       | 2            |	Chiefdom 2 |	1                             |
| Chiefdom	     | 3	          | Chiefdom 3 |	2                             |
| Chiefdom       | 4            |	Chiefdom 4 |	2                             |
| Chiefdom       | 5            |	Chiefdom 5 |	3                             |
| EA             | 1            |	EA 1       |	1                             |
| EA             | 2            |	EA 2       |	1                             |
| EA             | 3	          | EA 3	     |  2                             |
| EA	           | 3	          | EA 4	     |  2                             |
| EA	           | 3	          | EA 5	     |  3                             |

This hierarchy represents the following geographical structure:
-  Country
  - Province 1
    - District 1
      - Chiefdom 1
        - EA 1
        - EA 2
      - Chiefdom 2
        - EA 3
        - EA 4
    - District 2
      - Chiefdom 3
        - EA 5
      - Chiefdom 4
  - Province 2
    - District 3
      - Chiefdom 5
    - District 4
  - Province 3
    - District 5

Finally, the config.csv file is a comma separated CSV file without headers:
```csv
Province,1,Province 1,
Province,2,Province 2,
Province,3,Province 3,
District,1,District 1,1
District,2,District 2,1
District,3,District 3,2
District,4,District 4,2
District,5,District 5,3
Chiefdom,1,Chiefdom 1,1
Chiefdom,2,Chiefdom 2,1
Chiefdom,3,Chiefdom 3,2
Chiefdom,4,Chiefdom 4,2
Chiefdom,5,Chiefdom 5,3
EA,1,EA 1,1
EA,2,EA 2,1
EA,3,EA 3,2
EA,3,EA 4,2
EA,3,EA 5,3
```

Of course, hierarchy levels (in the previous example Province, District,
Chiefdom and Enumeration Area or EA) can be completely customized according to
the geopolitical reality of a concrete geographical area.

## How to install EpiSample on an Android device
1. If EpiSample, ODK Collect or ODK Survey were previously installed on the
current device, uninstall them and remove any folder (from the device internal
storage or sdcard) related to any of these applications:
```
/episample
/opendatakit
/odk
```
2. Install EpiSample App from the [Google Play Store](https://play.google.com/store/apps/details?id=org.path.episample.android)
(This manual was produced by using the 1.0.5 version).
3. Run EpiSample once to create the EpiSample folder and database on the device
(internal storage or sdcard).
4. Copy config.csv file to the Android device (internal storage or sdcard):
```
/episample/survey/metadata/placeName/config.csv
```

## Before configuring EpiSample
As it was commented in the Features section of the about page, EpiSample:
> Send out multiple teams with multiple devices to conduct a census and
aggregate all of the census data onto one device (such as a team leader device)
for sampling, **without the need for a laptop, Internet or cables**.

The EpiSample App allows to communicate EpiSample instances among
different Android devices by using Wi-Fi Direct technology. Therefore, the
EpiSample App may be configured as the team leader device or as an enumerator
device (In the configuration section in this page will be shown how to do this).

![EpiSample Wi-Fi Direct Communication](https://github.com/maxramirez84/EpiSample/blob/master/documentation/images/episample_wifi_direct_communitation.png?raw=true)

Therefore, it is useful to rename Android devices in order to identify them
during this communication. For renaming the Android devices just follow the next
steps:
1. Go to Android settings.
2. Tap the Wi-Fi button.
3. Make sure Wi-Fi is enabled or enable it.
4. Tap the option button (either the hardware button or the three dots in the
upper-right corner, if the device doesn't have a hardware option button).
5. This should bring up a list of items including Wi-Fi Direct, or an Advanced
Settings button which opens this list of items. Click on the Wi-Fi Direct
option.
6. Tap again the option button and then Configure Device.
7. Enter the device name and tap on Save.

**Note:** A good practice here is to label all the devices and use this
identification in the Wi-Fi Direct configuration.

## How to configure EpiSample App
### Task 1: Link device with ODK Aggregate
The first task to do is linking the Android device which will transfer the data
to the ODK Aggregate server:
1. Open the EpiSample App.
2. Tap the option button (either the hardware button or the three dots in the
upper-right corner, if the device doesn't have a hardware option button).
3. This should bring up a list of items including Change Settings. Click on
Change Settings.
4. In the Change Settings view you may configurate:
  - The ODK Aggregate server parameters.
  - The Client settings ??????
  - The interviewer and device information.
5. In the server section complete the **URL**, **Username** and **Password**
parameters (Usually, it is not needed to touch the other server parameters. For
a complete description of all the parameters go to the components page).

### Task 2: Setup interviewer/device information
The second task is to setup which user will be using this EpiSample instance and
from which device. This is done in the Change Settings view too:
1. In the Change Settings view, scroll down until the interviewer/device info
section.
2. Complete the *Interviewer Name*, *Phone Number* and *Device Name*.

**Note:** The device name is used to record the name of the device. The name is
typicality a name or ID that is physically painted or labeled on the device.
This is independent from what is set in the Wi-Fi Direct settings although you
can may use the same value.

### Task 3: Load place name list
The third task is to load the place name list to the EpiSample database. This is
basically parsing the config.cvs file with the geographical hierarchy:
1. Tap the option button from the home view (either the hardware button or the
three dots in the upper-right corner, if the device doesn't have a hardware
option button). This should bring up a list of items including Admin Settings.
Click on Admin Settings.
2. Click on Place Name List and then on the Load button.

### Task 4: Configure Collect module
The fourth task is to setup the Collect Module settings:
1. Tap the option button from the home view (either the hardware button or the
three dots in the upper-right corner, if the device doesn't have a hardware
option button). This should bring up a list of items including Admin Settings.
Click on Admin Settings.
2. Scroll down until the Collect Module Setting section. In this section you may
configurate the Collect view:
  - **GPS Accuracy Thresholds:** You can define here the worst accuracy that
  points may have. If this parameter is defined to 10 meters, during the
  collection process if some GPS point has a worse accuracy (ex. 20 meters), the Collect module will warn about it, and *if the enumerator records the point
  anyway, it will be stored as Invalid*.  
<p align="center"><img width="300" alt="Collect Module Invalid Point" src="https://github.com/maxramirez84/EpiSample/blob/master/documentation/images/episample_collect_gps_invalid.png?raw=true" /></p>

  - **Require Comment:** The Collect view, among other information allows to
  attach a comment for each collected point. This parameter indicates whether
  this comment is mandatory or not.
  - **Auto Increment House Number:** <img width="40" alt="This is not working as expected" src="https://github.com/maxramirez84/EpiSample/blob/master/documentation/images/bug.jpg?raw=true" /> The Collect view, among other information
  allows to assign a House Number, which can be whatever number or a sequence of
  auto increment numbers managed by EpiSample. This parameter indicates if the
  auto increment feature is enabled.
  - **Allow to Edit Saved Data:** <img width="40" alt="This is not working as expected" src="https://github.com/maxramirez84/EpiSample/blob/master/documentation/images/bug.jpg?raw=true" /> EpiSample allows to edit census points. Indeed, in the Admin
  Settings view, there is a parameter called *Edit Census* inside the *User Can
  Access Main Menu Items* section. It is not clear what is doing this parameter.
  In fact, if the *Edit Census* parameter is enabled, the *Allow to Edit Saved
  Data* parameter does not have any impact.
  - **Device has low quality GPS:** The Collect view, among other information
  allows to collect the GPS coordinates. In devices that have low GPS quality
  you may enable this parameter to add a delay while collecting GPS information.
  Initially, giving more time to the device to collect GPS data increases GPS
  accuracy.
  - **Delay (Minute:Second):** If the last parameter is enabled, you can
  define the duration of the delay while collecting GPS information here. By
  default it is 30 seconds.
  <p align="center"><img width="300" alt="Collect Module GPS Delay" src="https://github.com/maxramirez84/EpiSample/blob/master/documentation/images/episample_gps_delay.png?raw=true" /></p>

### Task 5: Select team leader device
As it was already explained in the Before configuring EpiSample section of
this page, EpiSample App may be configured as the team leader device os an
enumerator device. Thus, the Send/Receive module allows the data collection
team to aggregate all the collected data on the team leader device through Wi-Fi
direct technology, i.e. without the need for a laptop, Internet or cables. This configuration is done in the Admin Settings view:
1. Tap the option button from the home view (either the hardware button or the three dots in the upper-right corner, if the device doesn't have a hardware option button). This should bring up a list of items including Admin Settings. Click on Admin Settings.
2. Scroll down until the Send/Receive Module Setting section:
  - **Device belongs to team lead:** In the Android device that will be used by
  the team leader for data aggregation, this parameter must be enabled.
  - **Turn on and off WiFi automatically:** In order to save device battery,
  EpiSample allows to work with the Android Wi-Fi feature disabled. If this
  parameter is enabled, the App will enable the Android Wi-Fi automatically when
  required (i.e. when transferring data).

### Task 6: Protect administration settings
Because any user may access initially the Admin Settings view, those critical
parameters as **GPS Accuracy Thresholds** or **Edit Saved Form** could be
altered by any field worker. For protecting these settings:
1. Tap the option button from the home view (either the hardware button or the three dots in the upper-right corner, if the device doesn't have a hardware option button). This should bring up a list of items including Admin Settings. Click on Admin Settings.
2. Click on Admin Password.
3. Enter and confirm an administrator password. Thus, any time any user click on
the Admin Settings button, EpiSample will require a password for opening this
view.
