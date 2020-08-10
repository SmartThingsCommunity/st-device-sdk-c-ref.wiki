Default UI Display configuration has created when Default Profile is created by Developer Workspace.
This document describe how to customize UI - especially number of listed items.

1. Prerequisite.  
 Create Project &rightarrow; Create Device Profile (including `Activity Lighting Mode` capability for example)  &rightarrow; Create Device Onboarding &rightarrow; Deploy to Test &rightarrow; Add Test Devices
2. Downloading device_configuration.json  
 Go to Project &rightarrow; Device Profile &rightarrow; **UI Display** tab  
 Download _device_configuration.json_  
 ![download device configuration](./resources/download_device_configuration.png)
3. Editing `device_configuation.json` file  
    * find `activityLightingMode` section at "detailedView", "automation / conditions", "automation / actions"  
    ```json
    {
      "component": "main",
      "capability": "activityLightingMode",
      "version": 1,
      "values": []
    },
    ```  
    * specify wanted-items for this capability - use `reading`, `writing`, `day` and `night` mode only while this capability has additional `computer`, `sleepPreparation` items also - at **values** array  
    ```json
    {
      "component": "main",
      "capability": "activityLightingMode",
      "version": 1,
      "values": [
          {
            "key": "lightingMode.value",
            "enabledValues": [
                "reading",
                "writing",
                "day",
                "night"
            ]
          },
          {
            "key": "setLightingMode",
            "enabledValues": [
                "reading",
                "writing",
                "day",
                "night"
            ]
          }
      ]
    },

    ```  

4. Uploading device_configuration.json  
 Check _Use customized Device Configuration_  
 ![check use customized device configuration](./resources/check_use_customized_device_configuratioin.png)  
 Upload edited device_configuration.json file  
 ![upload device configuration](./resources/upload_device_configuratgion.png)

5. Loading updated UI at mobile client   
 Updated UI configuration will be downloaded to device automatically after some time (12~24 hours depends on system) 
 You can force download UI configuration by refreshing `AppData`   

   __[Android/Galaxy client]__ Go to System settings &rightarrow; Apps &rightarrow; find "SmartThings" &rightarrow; Storage &rightarrow; Clear data &rightarrow; Launch SmartThings Applincation & Select Device Card  

6. You can find more information from below links
   * https://community.smartthings.com/t/custom-capability-and-cli-developer-preview/197296
   * https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Capability-Presentations 
   * https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Device-Configurations 
   * https://github.com/SmartThingsCommunity/smartthings-cli/wiki/Presentation-Display-Types 
