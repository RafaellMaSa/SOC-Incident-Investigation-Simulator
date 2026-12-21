## seccessfull authentications

SigninLogs
| where UserPrincipalName in ("jsmith@contoso.com","rwilliams@contoso.com")
| where ResultType == 0
| project
    TimeGenerated,
    UserPrincipalName,
    IPAddress,
    Location,
    DeviceDetail,
    AuthenticationRequirement,
    AppDisplayName
| order by TimeGenerated asc
## sumary 
shows athentication time line

## accessed applications
SigninLogs
| where UserPrincipalName in ("jsmith@contoso.com","rwilliams@contoso.com")
| summarize
    SignIns=count()
by
    UserPrincipalName,
    AppDisplayName
| order by SignIns desc

## summary 
shows the applications that have been accessed

## all activity M365 defender
CloudAppEvents
| where AccountDisplayName in ("jsmith","rwilliams")
| project
    Timestamp,
    AccountDisplayName,
    Application,
    ActionType,
    IPAddress
| order by Timestamp asc

## summary 
shows events like file download, mail read, mail deleted, rule created

## Administrative actions
AuditLogs
| where InitiatedBy.user.userPrincipalName in ("jsmith@contoso.com","rwilliams@contoso.com")
| project
    ActivityDateTime,
    OperationName,
    Result,
    InitiatedBy
| order by ActivityDateTime asc

## look for suspicious administrative actions 
