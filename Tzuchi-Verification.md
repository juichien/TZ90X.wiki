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

## Response & 2nd requests

    /EeeBook/AuthServlet
    ?MyAction=VerifyChallenge&
    challengeResponse=[smartCardResponse]

    /EeeBook/VerificationServlet
    ?MyAction=VerifyChallenge&
    encryptStr=[blowfishResult]

    /EeeBook/EmailVerificationServlet
    ?MyAction=VerifyChallenge
    &encryptStr=[blowfishResult]

    /EeeBook/VerificationServlet
    ?MyAction=VerifyChallenge
    &encryptStr=[blowfishResult]

# donation book related
## download
## upload
## enable/disable