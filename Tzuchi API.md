## Parameters
* [ldapId]
* [deviceSerial]
* [fwVer]
* [smartCardResponse]
* [blowfishResult]
* [guidOfAttachment]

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

# Smartcard/nfc verification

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

# Donation book related
## Download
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
## Download complete
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadComplete

    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &encryptStr=
    &MyAction=DownloadComplete
## Upload
    /EeeBook/UploadServlet
    field: "sn", [smartcardSerial]
    field: "random"
    [fileToUpload as octet-stream]
## Enable/disable donation book
    /EeeBook/EeeBookDisableEnrollServlet
    ?serial=[smartcardSerial]
    &eeeBookSN=
    &random=

    /EeeBook/EeeBookEnrollServlet
    ?serial=[smartcardSerial]
    &eeeBookSN=
    &random=
## Misc
    /EeeBook/ImmediateServlet
    /EeeBook/FontServlet?MyAction=lastModify
    /EeeBook/FontServlet?MyAction=fontsFile

# Tzuchi Feeds
    /EeeBook/ForumServlet?MyAction=forum_list
    /EeeBook/ForumServlet?MyAction=all_forum
    /EeeBook/ForumServlet?MyAction=one_attachment&attachmentId=[guidOfAttachment]
    /EeeBook/ForumServlet?MyAction=add_message
# Bookstore
    /EeeBook/BookServlet?MyAction=root_shelf&Submit=Get+Books
    /EeeBook/BookServlet?MyAction=my_bookcase&Submit=Get+Books
    /EeeBook/BookServlet?MyAction=shared_books&Submit=Get+Shared+Books
    /EeeBook/BookServlet?MyAction=personal_books&Submit=Get+Personal+Books
    /EeeBook/BookServlet?MyAction=books_list
    /EeeBook/BookServlet?MyAction=new_portal    
# Calendar
    /EeeBook/CalendarServlet?MyAction=all_unity
    /EeeBook/CalendarServlet?MyAction=all_ueunity
# Firmware Upgrade
    /InstallerServlet?MyAction=get_firmware_xml_tz902
    /InstallerServlet?MyAction=get_firmware_client_count
    /InstallerServlet?MyAction=get_firmware_patch&Patch=