Problems encountered: when joining ad-01 to servers on mgmt01- kerberos error, and when attempted to go to users and computers, error that says we are not admin. check whoami- your domain admin is emilie\administrator- if you are mgmt01-administrator, it means you are admin only on this computer and cannot use these features.

users: emilie\administrator: domain admin. emilie.resca: normal user. emilie.resca-adm: domain admin

mgmt- 10.0.5.10
fw- 10.0.5.2
ad-10.0.5.5
wks- 10.0.5.100