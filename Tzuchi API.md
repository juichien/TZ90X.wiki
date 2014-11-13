## Parameters
* [ldapId]
* [deviceSerial]
* [fwVer]
* [smartCardResponse]
* [blowfishResult]
* [guidOfAttachment]

# 1 Registration by ldap
    /EeeBook/VerificationServlet
    ?MyAction=Register
    &ldapId=
    &eeeBookSN=
    &birthMonth=
    &birthDay=
## Response
# 2 Registration by e-mail
    /EeeBook/EmailVerificationServlet
    ?MyAction=Register
    &email=
    &eeeBookSN=
    &password=
## Response
# 3 Generic verification
## 3-1 Session Init
    /EeeBook/VerificationServlet
    ?MyAction=GetRandomNumber
    &ldapId=
    &eeeBookSN=
    &fwVer=

    /EeeBook/EmailVerificationServlet
    ?MyAction=GetRandomNumber
    &eeeBookSN=
    &fwVer=
## 3-2 Response
    /EeeBook/EmailVerificationServlet
    ?MyAction=VerifyChallenge
    &encryptStr=[blowfishResult]

    /EeeBook/VerificationServlet
    ?MyAction=VerifyChallenge
    &encryptStr=[blowfishResult]
# 4 Smartcard verification (for donation book)
## 4-1 Session Init
    /EeeBook/AuthServlet
    ?MyAction=GetRandomNumber
    &serial=[smartCardSerial]
    &fwVer=
## 4-2 Response
    /EeeBook/AuthServlet
    ?MyAction=VerifyChallenge&
    challengeResponse=[smartCardResponse]
## 4-3 Download
    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &encryptStr=
    &MyAction=DownloadFile
    &ldap=
## 4-4 Download complete
    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &encryptStr=
    &MyAction=DownloadComplete
## 4-5 Upload
    /EeeBook/UploadServlet
    field: "sn", [smartcardSerial]
    field: "random"
    [fileToUpload as octet-stream]
## 4-6 Donation rights

# 5 NFC verification (for donation book)
## 5-1 Session Init
    /EeeBook/VerificationServlet
    ?MyAction=GetRandomNumber
    &ldapId=
    &eeeBookSN=[deviceSerial]
    &fwVer=

## 5-2 Response
    /EeeBook/VerificationServlet
    ?MyAction=VerifyChallenge&
    encryptStr=[blowfishResult]
## 5-3 Download
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadFile
    &ldap=
## 5-4 Download complete
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadComplete
## 5-5 Upload
## 5-6 Donation rights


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