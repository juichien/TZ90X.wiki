# Registration by ldap
    /EeeBook/VerificationServlet
    ?MyAction=Register
    &ldapId=
    &eeeBookSN=
    &birthMonth=
    &birthDay=
## Response
# Registration by e-mail
## Response
# Generic verification
    /EeeBook/VerificationServlet
    ?MyAction=GetRandomNumber
    &ldapId=
    &eeeBookSN=
    &fwVer=

    /EeeBook/EmailVerificationServlet
    ?MyAction=GetRandomNumber
    &eeeBookSN=
    &fwVer=

# smartcard/nfc verification
    /EeeBook/AuthServlet
    ?MyAction=GetRandomNumber
    &serial=[smartCardSerial]
    &fwVer=

    /EeeBook/VerificationServlet
    ?MyAction=GetRandomNumber
    &ldapId=
    &eeeBookSN=[deviceSerial]
    &fwVer=

# donation book related
## download
## upload
## enable/disable