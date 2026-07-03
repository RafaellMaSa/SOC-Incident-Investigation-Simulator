DeviceFileEvents
| where SHA256 == "8f3d8d6dcb8c4d8bb7f2f0f85a87d4f2a76d7ab0d7b45c3ef1b5b40a8d72a11e"
| project Timestamp, DeviceName, InitiatingProcessAccountName, FileName, SHA256
| order by Timestamp asc