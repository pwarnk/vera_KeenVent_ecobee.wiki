Welcome to the vera_KeenVent_ecobee wiki!
## Set Up
1. Apps>Develop apps>Luup files
       Upload D_KeenVent.xml
       Upload D_KeenVent.json
---
## Steps
1. Devices>+ Add Device
2. Generic ZigBee device
3. Next Next
      Device will probably be recognized as a smoke detector until Keen Home Smart Vents are registered with Mios
4. Select your new device
5. Advanced>Params
     Change category_num: 8
     Change subcategory_num: 0
6. Advanced>Variables
     Verify CurrentTemperature exist before proceeding
7. Advanced>Params
     Change device_type: urn:schemas-micasaverde-com:device:KeenVent:1
     Change device_file: D_KeenVent.xml
     Change device_json: D_KeenVent.json
---
# Notes
Debugging Mios Vera: http://wiki.micasaverde.com/index.php/Luup_Debugging


