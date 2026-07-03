DeviceNetworkEvents
| where RemoteUrl contains "quickpdf-converter.com"
| project Timestamp,
          DeviceName,
          InitiatingProcessAccountName,
          RemoteUrl,
          ActionType
| order by Timestamp asc