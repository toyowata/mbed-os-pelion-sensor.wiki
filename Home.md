## 1. Pelion Device Management tutorial with AWS IoT

Plelion Device Management is the Pelion One of the services that make up the IoT Platform, securely managing IoT devices. You can

There is also an evaluation account available for free. This document describes the devices running the Mbed OS and the Pelion Device. This document explains how to use the Management service, and how to use the program on the Mbed OS device side. For the build, we use Mbed Studio.

Click here for an overview of Pelion Device Management.
https://www.pelion.com/iot-device-management/

## 2. Preparation

* Account of Mbed developer site (os.mbed.com)
* [Seeed Wio 3G](https://os.mbed.com/platforms/seeed-wio-3g/)
* [GROVE - environmental sensor (BME280)](https://www.switch-science.com/catalog/3374/)
* [GROVE - Blue LED button](https://www.switch-science.com/catalog/5350/)
* [Mbed Studio IDE](https://os.mbed.com/studio/)

### 2.1 Get an account on the Mbed development site

This section describes the Mbed OS devices and Pelion Device Management services. You will need an account on the Mbed development site first as we will explain how to use it. If you don't have an account, you can find it here.

https://github.com/toyowata/create_mbed_account/blob/master/README.md

### 2.2 Get an account on the AWS

The example code in this tutorial shows how to use the Pelion Device Management Pelion Device from devices with embedded Client software Connects to the Management service, but can also connect to AWS services at the same time To use AWS IoT Core, please create a free AWS account.  For more detail, please see [this article](https://aws.amazon.com/jp/blogs/news/data-analysis-visualization-and-alert-notification-for-mcu-devices-with-pdm/) as well.


### 2.3 Install Mbed Studio

Install Mbed Studio for your host PC from the following URL.
https://os.mbed.com/studio/

## 3. Get a Pelion Portal Account and prepare to use the service

A free version of the cloud service account is available for evaluation purposes, with a limited feature-rich version of the account.
In your own account [console](https://console.mbed.com/), press the yellow button labeled `Learn how to connect` in Pelion Device Management.


<img width="400" alt="pdm-learn-how-to-connect.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/47573f9a-5ca2-6480-11ff-59d559ae6df7.png">

Press the `Activate your free access` button as the screen changes.

<img width="357" alt="pdm-activate-1.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/c64e066d-0ccc-d87c-9a7c-d46f79879a67.png">

From the following screen, press the `Activate Pelion Device Management account` button.

<img width="476" alt="pdm-activate-2.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/165eeeb9-0d7c-874b-5572-151e48ebf690.png">

When you press the button, the following message will be shown.

<img width="356" alt="pdm-success.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/baf53a76-f3d4-1103-87de-72ae826d97b1.png">

You are ready if you see below in your [console](https://console.mbed.com/).

<img width="400" alt="pdm-ready.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/1c09493a-dc20-f768-b995-f97c3e7484dc.png">

Press the `portal` button to access the Pelion Device Management portal. 
The first time you access the portal, you will be required to agree to the license terms.

### 3.1 Generate API key

Now, you have access to the portal site. You need to generate an API key to use for your account. You can access the following URL or click on the menu on the left side of the page and select [Access management] - [API keys].
https://portal.mbedcloud.com/access/keys

Click the `+ New API Key` button in the upper right corner of the screen.

<img width="600" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/706c9b77-92ad-b215-1c97-14c7c4205ed6.png">

The Create API Key dialog will open. Set the `API Key name` part to an arbitrary name. Specify the Administrators. Press the `Create API Key` button to generate an API key.

<img width="400" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/b41f240f-1b41-3d76-7524-ef059b8194a6.png">

Note: The API key generated here (a string beginning with "ak_") must be copied and the value must be saved. Please keep this in mind. For security reasons, you will not be able to retrieve the value of the API key from the portal site again. If you have lost the value of your API key, you will need to generate a new one.

<img width="400" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/98e24f0d-bd06-718d-dcfd-3e6a2d8bcba7.png">

### 3.2 Generate developer certificate

The next step is to generate the certificates required by the device at the time of service connection. Typically, the generation and writing of device certificates required for production is done through a factory-secured environment, but here we use a development certificate that is readily available at the time of development.
Go to the following URL or from the menu on the left, select [Device identity] - [Certificates].
https://portal.mbedcloud.com/identity/certificates/list

Click on the `+ New certificate` button in the top right corner of the screen and select `Create a developer certificate`.

<img width="600" alt="" src="https://dl.dropboxusercontent.com/s/zvkz7c9n6qdm8w5/portal_devcert1.png">

The `Name` part is auto-filled in, but you can change it as well. Press the `Create certificate` button to create a development certificate.

<img width="400" alt="" src="https://dl.dropboxusercontent.com/s/cr0rr4lx4lpdfpl/portal_devcert2.png">

## 4. Create example program for the device

Pelion Device Management Client on Mbed OS compatible devices to use the [Quick Connect Guide] (https://os.mbed.com/guides/connect-device-to-pelion/).

There is an example program in the Quick Connect Guide that has been tested to work. Simply import the example, configure it for your own account, you'll see the Pelion Device Management service is easy to use. While the Quick Connect Guide describes how to use the Mbed online IDE, this document will build the same example program in Mbed Studio, which is available in a local environment.

### 4.1 Importing and configuring example programs

This section explains how to use the Wio 3G board with cellular connection.

First, launch Mbed Studio.

<img width="160" alt="" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/4fbe1716-70d7-6d28-6657-e949ca1f8a92.png">

Next, select the menu [File] - [Import Program...] and enter the following link in the dialog that appears.
https://github.com/toyowata/mbed-os-pelion-sensor

<img width="300" src="https://dl.dropboxusercontent.com/s/aepz7g90o40wi8m/Screen%20Shot%202020-04-30%20at%2015.00.39.png">

Click the `Add Program` button to import the program. It may take some time to import the program depending on the condition of your connection. Please wait until the Background Task indicator in the lower right corner of the screen disappears.

<img width="300" alt="" src="https://dl.dropboxusercontent.com/s/y4w2ete5syekf10/bk_task.png">

When the list of the imported example program is clicked, the contents of the source file etc. used are displayed.

<img width="300" src="https://dl.dropboxusercontent.com/s/240805btbc2fk5l/00_project.png">

#### 4.1.1 Configuring various certificates for Pelion Device Management

Next, install the developer certificate required to connect to the service and update the firmware using the API key.
Click on the cloud-shaped icon on the left side of the screen. Press the gear icon in the top right corner of Pelion Device Management and enter the API key.

<img width="300" src="https://dl.dropboxusercontent.com/s/enfsl3cnifnloft/studio_pdm.png">

Paste the value of the API key generated from the portal into the `API Key` section and press the `Save` button.

<img width="400" src="https://dl.dropboxusercontent.com/s/tdi136u2halsgbi/studio_apikey.png">

Then select the developer certificate. Select the developer certificate under `Connect certificate`.
Enable the `Enable remote firmware update` checkbox. Press the `Done` button to close the dialog. The data of the development certificate is now added to the project.

<img width="400" src="https://dl.dropboxusercontent.com/s/faru416m49s43dn/studio_devcert.png">

#### 4.1.2 Cellular network configuration

If you have a cellular connection, such as Wio 3G, you need to set up your cellular connection according to the network you are using.
Click on `mbed_app.json` in the list of programs on the left to open it, and then click .
The `nsapi.default-cellular-apn' highlighted in the following screen etc. to appropriate values for the SIM card you are using.

<img width="600" src="https://dl.dropboxusercontent.com/s/dun4gsy291wtnmx/Screen%20Shot%202020-04-30%20at%2015.13.34.png">

For reference, an example of the setting values are shown below.

* SORACOM Air
```json
            "nsapi.default-cellular-apn"                : "\"soracom.io\"",
            "nsapi.default-cellular-sim-pin"            : null,
            "nsapi.default-cellular-username"           : "\"sora\"",
            "nsapi.default-cellular-password"           : "\"sora\""
```

* IIJmio
```json
            "nsapi.default-cellular-apn"                : "\"iijmio.jp\"",
            "nsapi.default-cellular-sim-pin"            : null,
            "nsapi.default-cellular-username"           : null,
            "nsapi.default-cellular-password"           : null
```

* docomo
```json
            "nsapi.default-cellular-apn"                : "\"spmode.ne.jp\"",
            "nsapi.default-cellular-sim-pin"            : null,
            "nsapi.default-cellular-username"           : "\"spmode\"",
            "nsapi.default-cellular-password"           : "\"spmode\""
```

<!--
|config|SORACOM Air|IIJmio|
|:---|:---|:---|
|`"nsapi.default-cellular-apn"`|`"\"soracom.io\""`|`"\"iijmio.jp\""`|
|`"nsapi.default-cellular-sim-pin"`|`null`|`null`|
|`"nsapi.default-cellular-username"`|`"\"sora\""`|`null`|
|`"nsapi.default-cellular-password"`|`"\"sora\""`|`null`|
-->

This completes the setup of the project on the device side.

### 4.2 Hardware connection setting

[Instructions here](https://seeedjp.github.io/Wiki/General/how_to_sim_tf-en) to Wio 3G with the help of insert the SIM card (this example program does not use a micro SD card).

This example program uses a temperature, humidity and pressure sensor and an LED button. Connect the BME280 sensor module to the I2C and the blue LED button to D20.

<img width="400" src="https://dl.dropboxusercontent.com/s/wfd5shdts0qegp7/IMG_8045.JPG">


Finally, connect the Wio 3G board to the host PC with a USB cable.

### 4.3 Build example program

Then build this example program.
Connect the board to the host computer with a USB cable and Mbed Studio will recognize the board.

Click on `Yes` if you are satisfied. You can also choose from the `Target` drop-down list later.

<img width="500" src="https://dl.dropboxusercontent.com/s/j589fxh7orugaaf/Screen%20Shot%202020-04-30%20at%2015.42.14.png">

Detected target boards are now enabled. Also, the Build, Run and Debug icons are now enabled.

<img width="300" src="https://dl.dropboxusercontent.com/s/dj8gya0iak3q7i0/Screen%20Shot%202020-04-30%20at%2015.50.18.png">

To build the example program, click on the build icon (with a hammer symbol). You should see the build progress in the Terminal window. If you see the name of the Image file at the end, the build was successful.
If you get an error, check the How to install the certificate part again.

<img width="600" src="https://dl.dropboxusercontent.com/s/hnbzcv5iytaak3r/Screen%20Shot%202020-04-30%20at%2015.56.44.png">

### 4.4 Run example code

You can see the log output of the program executed on the device from Mbed Studio.

Press the `Run Program` button and the built code is written to the target board.
The writing process takes about 30 seconds. After the writing is completed, press the reset button on the board to execute the program. Depending on the setting of the board, the program can be reset automatically.

Note: If the writing does not end normally, please refer to the Troubleshooting section.

<img width="300" src="https://dl.dropboxusercontent.com/s/j3kyp40p65ue77e/Screen%20Shot%202020-04-30%20at%2015.50.20.png">

Set the `Baud rate` on the serial console to 115200.

<img width="600" src="https://dl.dropboxusercontent.com/s/h8tdy0lxs9z9q2q/console_out.png">

You will see the following serial output log. If the `Account ID` or `Endpoint name` is displayed, the program is working properly.
This example code displays data (humidity, air pressure and temperature) obtained from the sensor every 5 seconds and update the value to the Pelion Device Management service. This value is written to a Pelion Device Management resource. Also, if the settings are made for your AWS account,  It will be published to the MQTT client in AWS IoT.

```
Mbed Bootloader
No Update image
[DBG ] Active firmware up-to-date
booting...
Application ready
Connect to network
Network initialized, connected with IP 10.129.102.246

Start developer flow
Create resources
Register Pelion Device Management Client

Client registered.
Account ID: 0160XXXXXXXXXX206ae5ecf600000000
Endpoint name: 017XXXXXXXXXX0000000000100138fbc
Device ID: 017XXXXXXXXXX0000000000100138fbc

Opening network interface...
Connecting to network
Network interface opened successfully.

[PDM] humidity = 61.56%, pressure =  994.48 hPa, temperature = 29.84 DegC
Time is now Thu Jun 11 11:36:22 2020
[AWS] Connecting to host xxxxxxxxxx-ats.iot.ap-northeast-1.amazonaws.com:8883 ...
[AWS] Connection established.
[AWS] MQTT client is trying to connect the server ...
[AWS] Client connected.

[AWS] Client is trying to subscribe a topic "cmd/area-1/device-1".
[AWS] Client has subscribed a topic "cmd/area-1/device-1".
[AWS] To send a packet, push the button on your board.

[PDM] humidity = 61.45%, pressure =  994.15 hPa, temperature = 29.84 DegC
{"humidity":61.45, "pressure": 994.15, "temperature":29.84}

[AWS] Message published.
[PDM] humidity = 61.53%, pressure =  994.21 hPa, temperature = 29.83 DegC
{"humidity":61.53, "pressure": 994.21, "temperature":29.83}
```

You can also press the blue LED button to increment the count value. This value is written to the Pelion Device Management resources. At the same time, it is also published to the AWS IoT MQTT client.

```
[PDM] Counter 1
{"is_button_clicked":true,"count":1}

[AWS] Message published.
[AWS] Message arrived:
{"is_button_clicked":true,"count":1}

[PDM] Counter 2
{"is_button_clicked":true,"count":2}
```

## 5. Verify the connection on the website
### 5.1 Check out the Pelion Device Management portal

Verify that the device is registered correctly from the portal site.
Login to the portal site. From the menu, select [Device directory] - [Devices] to verify that the device is registered.
Registered and accessible devices are marked green in the `Status` field.

<img width="1358" alt="Screen Shot 2020-04-10 at 18.28.12.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/d209336e-de2f-4776-aea7-5e7c7cbb5a39.png">

When you click on a registered device, various information will be displayed.

<img width="1358" alt="Screen Shot 2020-04-10 at 18.28.22.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/9ba97570-1185-b46a-86a1-2bee8ee025a3.png">

Click the [Resources] tab to view the [OMA LWM2M Specification](https://omaspecworks.org/what-is-oma-specworks/iot/lightweight-m2m-lwm2m/) compliant resource path of the device is displayed.
Click on `/3200/0/5501` (the resource assigned to Digital Input, which is used as a counter value in the example code).

<img width="1358" alt="Screen Shot 2020-04-10 at 18.29.13.png" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/2b07f2e7-22e7-4e81-6bf0-2c2dcf8646ef.png">

When you click on `/3200/0/5501`, the counted-up value is graphed and the value is updated by pressing the blue LED button.

<img width="600" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/75582/9ab8107c-8a29-b0e4-e31b-00b98b452049.png">

In addition, the data obtained from the sensor is written to the following resource paths that comply with the OMA LWM2M standard. You can also view these values by clicking on the corresponding resource.


|Type|Resource path|unit|
|---|---|---|
|Temparature|/3303/0/5700|deg C|
|Humidity|/3304/0/5700|%|
|Pressure|/3323/0/5700|hPa|

### 5.2 Check out the AWS Management Console

Follow these steps to connect to the Pelion Device Management service has been confirmed. In this example code, you can also connect to AWS IoT Core at the same time. The setup instructions are [here](https://aws.amazon.com/jp/blogs/news/data-analysis-visualization-and- alert-notification-for-mcu-devices-with-pdm/).

Log in to the AWS Management Console and go to the AWS IoT Core page.
Select `Test` from the menu on the left side.

When the MQTT client appears, select `subscribe to topic`, enter `data/area-1/device-1` in the `topic subscription` field and press the `subscribe to topic` button.

<img width="600" src="https://dl.dropboxusercontent.com/s/if3hhfpeti7el5e/aws_topic1.png">

A message is published every five seconds from the device and displayed on the AWS managed console side.

<img width="600" src="https://dl.dropboxusercontent.com/s/fv5zy4gocpciakq/aws_topic2.png">

Choose `Publish to topic`, type `cmd/area-1/device-1` in the text box and press the `Publish to topic` button.

<img width="600" src="https://dl.dropboxusercontent.com/s/hnib661sk0xb1f5/aws_publish.png">

A message is issued and displayed in the device's log.

```
[AWS] Message arrived:
{
  "message": "Hello from AWS IoT console"
}
```

## 6. Trouble-shooting

### 6.1 If you can't write to the Wio 3G target board

When the `Run program` button is pressed, the message `Erasing Chip 0%` is displayed and the program cannot be written.
In that case, please try one of the following methods

#### 6.1.1 Erase all target flashes

* Quit Mbed Studio
* Create a file named `erase.act` (whose contents can be empty)
* Copy `erase.act` to the device's mass storage drive (DAPLINK)
* Wait until the mass storage drive is unmounted and remounted
* Press the `Run program` button to write to Mbed Studio.

#### 6.1.2 Writing from Terminal Window

* Quit and restart Mbed Studio
* Click the `Build program` button to build the program (do not click the `Run program` button)
* After the program is built, select [Terminal]-[New Terminal] on the menu
* Enter the following command on the terminal to write to the flash memory (on Windows, use the `copy` command and specify the name of the mounted drive)

```
$ cd mbed-os-pelion-sensor 
$ cp BUILD/WIO_3G/ARMC6/mbed-os-pelion-sensor.bin /Volumes/DAPLINK
```

* Wait until the mass storage drive is unmounted and remounted
* Press the reset button on top of the board and check the device's log on the serial console (`__ Seeed Wio 3G`).

## 7. Other information

In this document, I've described the procedure for using Seeed Wio 3G (cellular connection). We have verified that the example code works on the following Mbed OS target boards. If you are using Mbed Studio, the target is automatically set when the board is connected.
 
[Renesas GR-LYECHEE](https://os.mbed.com/platforms/Renesas-GR-LYCHEE/) (Wi-Fi)  
[Renesas GR-PEACH](https://os.mbed.com/platforms/Renesas-GR-PEACH/) (Ethernet)  
[NXP FRDM-K64F](https://os.mbed.com/platforms/FRDM-K64F/) (Ethernet)  
[ST NUCLEO-F429ZI](https://os.mbed.com/platforms/ST-Nucleo-F429ZI/) (Ethernet)  
