Welcome to the vera_KeenVent_ecobee wiki!
## Set Up
1. Apps>Develop apps>Luup files
2. Upload D_KeenVent.xml
3. Upload D_KeenVent.json

## Steps
1. Devices>+ Add Device
2. Generic ZigBee device
3. Next> Next> Device will probably be recognized as a smoke detector until Keen Home Smart Vents are registered with Mios
4. Select your new device
5. Advanced>Params
6. Change category_num: 8
7. Change subcategory_num: 0
8. Advanced>Variables Verify CurrentTemperature exist before proceeding
9. Change device_type: urn:schemas-micasaverde-com:device:KeenVent:1
10. Change device_file: D_KeenVent.xml
11. Change device_json: D_KeenVent.json

### Notes
Debugging Mios Vera: http://wiki.micasaverde.com/index.php/Luup_Debugging


