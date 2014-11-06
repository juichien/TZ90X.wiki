# Registration by ldap
    /EeeBook/VerificationServlet
    ?MyAction=Register
    &ldapId=
    &eeeBookSN=
    &birthMonth=
    &birthDay=
## Response
# Registration by e-mail
    /EeeBook/EmailVerificationServlet
    ?MyAction=Register
    &email=
    &eeeBookSN=
    &password=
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
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadFile
    &ldap=

    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &encryptStr=
    &MyAction=DownloadFile
    &ldap=
## download complete
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadComplete

    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &encryptStr=
    &MyAction=DownloadComplete
## upload
    /EeeBook/UploadServlet
    field: "sn", [smartcardSerial]
    field: "random"
    [fileToUpload as octet-stream]
## enable/disable donation book
    /EeeBook/EeeBookDisableEnrollServlet
    ?serial=[smartcardSerial]
    &eeeBookSN=
    &random=

    /EeeBook/EeeBookEnrollServlet
    ?serial=[smartcardSerial]
    &eeeBookSN=
    &random=