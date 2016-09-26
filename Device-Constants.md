It is possible to use device data using the following device constants:  

- device_manufacturer
- device_model
- device_android_version
- device_ip_address

###Examples

```xml
<edit_text_id>device_android_version</edit_text_id>
```
should use Android version of the device as input for EditText with id #edit_text_id'. E.g. 21  
 
```xml
<edit_text_id>Device has android version &device_android_version;</edit_text_id>
```
should use 'Device has android version ' plus Android version of the device as input for EditText with id #edit_text_id'. E.g. Device has android version 21