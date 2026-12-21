## evidence 001

User:
jsmith@contoso.com

09:57 UTC
Location:
San José, Costa Rica

IP:
190.10.45.77

Result:
Success

MFA:
Successful

--------------------------------

10:06 UTC
Location:
Frankfurt, Germany

IP:
185.220.101.15

Result:
Success

MFA:
Not Required

--------------------------------

10:39 UTC
Location:
San José, Costa Rica

IP:
190.10.45.77

Result:
Success

MFA:
Successful

## Sumary 
In a window of 42 minutes three logs were registrated, two of them were in Costa Rica with the same IP and MFA succesfuled and other was in Germany and MFA was not required. there are five possible couses why the mfa was not required: trustful devices, safe networks, usual location, behavior evaluation and grace time. to see if one of those was fullfil more investigation are needed 

## Evidence 002

Authentication Details

Sign-in Risk:
Medium

Device:
Unknown

Operating System:
Windows 11

Browser:
Chrome

MFA Requirement:
Not Required

Reason:
MFA claim satisfied by previously issued token

Session ID:
A31F2D9C
## Sumary 
unknown device, and use a previouly issued token 
## evidence 003

Session Start:
09:56 UTC

Session Created From:
San José, Costa Rica

Original Device:
WIN11-LAPTOP-05

Current Session Activity:
10:06 UTC

Location:
Frankfurt, Germany

Device:
Unknown

User Agent:
Chrome 138

Token ID:
Same as original session

## Sumary 
                    session at 9:56           |       session at 10:07
    --------------|---------------------------|----------------------------                
    session start | Costa Rica                |       Germany
    Device        | WIN11-LAPTOP-05           |       Unknown
    tokenid       | original                  |       same as original

    Session ID: A31F2D9C

## evidence 004

Session Created:
09:56 UTC

Original Device:
WIN11-LAPTOP-05

Original Location:
San José, Costa Rica

Original Public IP:
190.10.45.77

Authentication Method:
Password + MFA

------------------------------------------------

Subsequent Activity

10:06 UTC

Location:
Frankfurt, Germany

Public IP:
185.220.101.15

Device:
Unknown

User Agent:
Chrome 138

Token ID:
Same Token ID as original session

Conditional Access:
No new MFA required

------------------------------------------------

Session End:
Still Active

## evidence 005
Device: WIN11-LAPTOP-05

09:53 UTC

Alert:
Possible Browser Credential Theft

Status:
Informational

Evidence:
Chrome extension installed two days ago

Extension Name:
QuickPDF Converter

Reputation:
Low

No malware detected.

## evidence 006
Browser:
Google Chrome

Extension:
QuickPDF Converter

Installed:
2026-06-18

Permissions:

✓ Read and change all your data on websites.

✓ Read browsing history.

✓ Manage downloads.

✓ Read cookies.

Publisher:

Unknown

Digital Signature:

None

Known Reputation:

Associated with several phishing campaigns.

Previous Defender Incidents:

Used to steal browser session cookies.

## sumary 
suspicious facts about the extension: publisher unknown, no digital signature, bad reputation and previous incidents 


## evidence 007 
Extension:
QuickPDF Converter

Extension ID:
fmkadmapgofadopljbjfkapdkoienihi

SHA-256:
8f3d8d6dcb8c4d8bb7f2f0f85a87d4f2a76d7ab0d7b45c3ef1b5b40a8d72a11e

## evidence 008
Búsqueda por SHA-256

Device	            User	            Date
WIN11-LAPTOP-05	    jsmith	            2026-06-18
HR-LAPTOP-02	    amartinez	        2026-06-19
SALES-LAPTOP-11	    rwilliams	        2026-06-19

## evidence 009
Search for the same url with extension name quickpdf

Timestamp (UTC)	        Device Name	            User	                Remote URL
2026-06-18 14:32	WIN11-LAPTOP-05	            jsmith@contoso.com	    hxxps://quickpdf-converter[.]com/download/extension.crx
2026-06-19 08:14	HR-LAPTOP-02	            amartinez@contoso.com	hxxps://quickpdf-converter[.]com/download/extension.crx
2026-06-19 11:47	SALES-LAPTOP-11	            rwilliams@contoso.com	hxxps://quickpdf-converter[.]com/download/extension.crx

## sumary
Domain:
quickpdf-converter.com
Artifact:
extension.crx 

## evidence 010
Users that established contact with the domain 

Timestamp	        Device	            User	        Action	             URL
2026-06-18 14:30	WIN11-LAPTOP-05	    jsmith	        ConnectionSuccess	quickpdf-converter.com  install 
2026-06-19 08:12	HR-LAPTOP-02	    amartinez	    ConnectionSuccess	quickpdf-converter.com  install
2026-06-19 11:45	SALES-LAPTOP-11	    rwilliams	    ConnectionSuccess	quickpdf-converter.com  install
2026-06-19 13:51	FINANCE-PC-03	    lgarcia	        ConnectionSuccess	quickpdf-converter.com
2026-06-19 15:18	IT-LAPTOP-08	    pfernandez	    ConnectionSuccess	quickpdf-converter.com

## evidence 011

Recipient	            Subject	                        Sender	                        URL Clicked 	Attachment
jsmith@contoso.com	    New PDF Converter Available	    updates@quickpdf-converter.com	    Yes	         No
amartinez@contoso.com	New PDF Converter Available	    updates@quickpdf-converter.com	    Yes	         No
rwilliams@contoso.com	New PDF Converter Available	    updates@quickpdf-converter.com	    Yes	         No
lgarcia@contoso.com	    New PDF Converter Available	    updates@quickpdf-converter.com	    Yes	         No
pfernandez@contoso.com	New PDF Converter Available	    updates@quickpdf-converter.com	    Yes	         No
mrojas@contoso.com	    New PDF Converter Available	    updates@quickpdf-converter.com	     No	         No
dlopez@contoso.com	    New PDF Converter Available	    updates@quickpdf-converter.com	     No	         No

## sumary 
an amount of 7 users recieve the same email from the same sender 

## evidence012

| User       | Impossible Travel | Unknown Device | MFA Required | Token Reused |
| ---------- | ----------------- | -------------- | ------------ | ------------ |
| jsmith     | yes               | yes            | No           | yes          |
| amartinez  | no                | no             | Yes          | no           |
| rwilliams  | yes               | yes            | No           | yes          |
| lgarcia    | no                | no             | Yes          | no           |
| pfernandez | no                | no             | Yes          | no           |

## sumary 
there are two users with the same pattern of compromise (imposible travel, unknow device, Mfa not required, token reused) jsmith, rwilliams and three exposed users 

## evidence 013
jsmith
09:56
Login Costa Rica

09:57
MFA

10:06
Session reused Germany

10:08
Exchange Online

10:09
Mailbox viewed

10:11
Inbox search executed

10:13
SharePoint accessed

10:17
Downloaded:
Payroll_2026.xlsx


rwilliam

11:42
Login Costa Rica

11:44
Session reused Germany

11:46
Exchange Online

11:48
Outlook Rule Created

11:49
Rule:
Move invoices to RSS Feeds

11:52
Mailbox accessed

11:55
Session terminated