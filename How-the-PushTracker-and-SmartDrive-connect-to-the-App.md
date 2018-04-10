This page covers how the PushTracker and SmartDrive function as Bluetooth central and Bluetooth peripheral devices, respectively, as well as how they communicate with each other and the app to handle controls, data, and over-the-air (OTA) firmware updates.

* auto-gen TOC:
{:toc}

## How the PushTracker Communicates with the Phone

The PushTracker is a **Bluetooth Central** device - just like a phone or computer.  This means that it does not advertise services like a peripheral does but instead scans for peripherals which are advertising certain services (with associated characteristics / descriptors).  The two types of services that it searches for are
  * The App Service [`9358ac8f-6343-4a31-b4e0-4b13a2b45d86`] - this service has these characteristic UUIDs:

    ```
    58daaa15-f2b2-4cd9-b827-5807b267dae1,
    68208ebf-f655-4a2d-98f4-20d7d860c471,  // this is the one the app should call setValue() on and notifyCharacteristicChanged()
    9272e309-cd33-4d83-a959-b54cc7a54d1f,  // this is the one the app should send OTA data to
    8489625f-6c73-4fc0-8bcc-735bb173a920,
    5177fda8-1003-4254-aeb9-7f9edb3cc9cf
    ```

    These characteristics should all have 
      * **properties** `read, write, notify`,
      * **permissions** `read, write`
      * default value of `0` (`UINT8`)
      * **WRITE_TYPE_DEFAULT**
      * These descriptors:
      
        ```
        2900
        2902
        ```

        where each descriptor should have:
          * **permissions** `read, write`
          * default value `[0x00, 0x00]`


  * The SmartDrive Service [`0cd51666-e7cb-469b-8e4d-2742f1ba7723`]- this service has these characteristic UUIDs:

    ```
    e9add780-b042-4876-aae1-112855353cc1,  // this is the control characteristic - to which the app should send smart drive packets
    ```

    You can see an example of some SmartDrive connection management code in [nodejs-bluetooth/SmartDrive.js](https://github.com/Max-Mobility/nodejs-bluetooth/blob/master/smartDrive.js) - and even see a full OTA process at [line 230](https://github.com/Max-Mobility/nodejs-bluetooth/blob/master/smartDrive.js#L230)


### Pairing

If the phone is advertising the `App` service etc. mentioned above, then the PushTracker will be able to find it when it scans for available devices advertising a service with that UUID.  When the user requests the PushTracker to pair to the phone (from within the PushTracker's settings menu) it will scan for the App and send a pairing request to the first device that it finds.  If the user accepts the pairing request on the phone then the PushTracker will be notified that the bonding was successful and will save the bonding information on the PushTracker.  From that point on the user can simply press the right button to initiate a connection to the bonded phone.

**Note:** on Android, the app has to listen for the bonding event so that after bonding succeeds it can delete the bonding information on the phone's side.  This must be done because the PushTracker does not support encrypted connections - and Android will automatically encrypt connections to the PushTracker if the bonding information is saved on the phone (which it is by default).

### Connecting

Since the PushTracker is the Central / Master, the phone cannot initiate a connection to a PushTracker - and must advertise the App service and wait for the user to initiate a connection on the PushTracker.  When the PushTracker connects, it will subscribe to all the characteristics of the App after which it will send
  * its current `Settings`
  * all `DailyInfo` data for days that have not been sent to a phone before (after which they will be deleted from the PushTracker)
  * the current day's `DailyInfo`
  * the current day's `ErrorInfo`

While connected the App can send a `Wake` command to see if the PushTracker is still connected - the PushTracker will respond with a `Ready` packet.

### Modes of Communication

## How the SmartDrive Communicates with the Phone

### Connecting

### Modes of Communication

## How the Eval App pages interact with the PushTracker

## How the Eval App pages interact with the SmartDrive
