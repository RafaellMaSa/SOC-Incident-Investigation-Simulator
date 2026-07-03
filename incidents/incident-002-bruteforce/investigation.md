## Incident information 
Supicious failed logs, in a short time window (9:00 - 9:15 UTC) were 37 failed logs attemps, those logs were lacated in Germany (IP:185.220.101.25) unmatching with the user that is from Costa Rica. From those 37 attemps there were 1 succesful login, the password was not reset and the MFA was enabled 

## Executive Summary 
The initial investigation identified indicatiors with a potential Brute-force attack againts the user jsmith@contoso.com. Including several failed logs attemps and out of range ip source. Futher investigation is required to determine whether the successful authentication was legitimate or indicative of account compromise  

## Initial alert 
Between 9:00 and 9:15 UTC were detected 37 failed logs attempts and 1 succesful login for the accuount jsmith@contoso.com, those attemps were made it in germany, while the user is known to operate from Costa Rica. The MFA was enable at the time of the event 

## Evidence collected 
Evidence                      |      Value
------------------------------|-------------------------
User account                  |      jsmith@contoso.com
Source IP                     |      185.220.101.25
Failed login attempts         |      37
Successful logins             |      1
Source Country                |      Germany
Expected Country              |      Costa Rica
MFA enabled                   |      Yes

The most concerning indicator is the successful authentication following 37 longin attempts from an unusual geographic location. further investigation is required to determine whether the successful login was performed by the ligitimate user or by an unauthorized actor 

Sentinel confirms that the only succesful log attempt was at 9:14 UTC, from the IP 190.10.50.20 matching with the Costa Rica geolocalization also there were a succesful MFA challenge, all the clues point out that was an attempt of brute-force attack made it by an unauthorized actor from germany. the attack was failed because the attacker was not able to log in the attacked account. risk level low   

Additional investigation revealed that the successful authentication ocurred from IP address 190.10.50.20 located in Costa Rica, matching the user's expected geographic location the successful login was protected by MFA and was successfully completed. Based on the available evidence, the failed authentication attempts originated from Germany appear to be consistent with a brute-force attempt againts the account. However, no evidence was found indicating that the attacker succesfully autheticated or compromised the account 

## MITRE ATT&CK Mapping 
## Tactic
Credential Access 
## Technique 
T1110 
## Description
The attacker attempt to gain access to a valid account through repeated authentication attemps 



## References 

MITTRE ATT&CK - T1110: Brute Force 
https://attack.mitre.org/techniques/T1110/

MITRE ATT&CK - T1110.001: Password Guessing
https://attack.mitre.org/techniques/T1110/001/