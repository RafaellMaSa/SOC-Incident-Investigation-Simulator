DeviceNetworkEvents
| where RemoteUrl contains "quickpdf"
| project Timestamp, DeviceName, InitiatingProcessAccountName, RemoteUrl
| order by Timestamp asc

## result 
Timestamp (UTC)	        Device Name	            User	                Remote URL
2026-06-18 14:32	WIN11-LAPTOP-05	            jsmith@contoso.com	    hxxps://quickpdf-converter[.]com/download/extension.crx
2026-06-19 08:14	HR-LAPTOP-02	            amartinez@contoso.com	hxxps://quickpdf-converter[.]com/download/extension.crx
2026-06-19 11:47	SALES-LAPTOP-11	            rwilliams@contoso.com	hxxps://quickpdf-converter[.]com/download/extension.crx