DeviceEvents
| where ActionType == "BrowserExtensionInstalled"
| where AdditionalFields contains "QuickPDF Converter"
| project Timestamp, DeviceName, InitiatingProcessAccountName, AdditionalFields
| order by Timestamp asc