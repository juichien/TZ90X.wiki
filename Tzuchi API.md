## Questions
1. 3-3 用 random 但 4-3 用 encryptStr 的目的是？
2. 3-1 的 serial 到底是？

## Parameters
* [ldapId]
* [deviceSerial]
* [fwVer]
* [smartCardResponse]
* [blowfishResult]
* [guidOfAttachment]

# 1 Registration 
## 1-1 By ldap
    /EeeBook/VerificationServlet
    ?MyAction=Register
    &ldapId=
    &eeeBookSN=
    &birthMonth=
    &birthDay=
## 1-2 By e-mail
    /EeeBook/EmailVerificationServlet
    ?MyAction=Register
    &email=
    &eeeBookSN=
    &password=
## 1-3 Response
    <?xml version='1.0' encoding='UTF-8' ?><result>
    <key>148ee69b92400010</key>
    <name>某某人</name>
    <faultString></faultString></result>
# 2 Generic verification
## 2-1 Session init by ldap
    /EeeBook/VerificationServlet
    ?MyAction=GetRandomNumber
    &ldapId=
    &eeeBookSN=
    &fwVer=
## 2-2 Session init by e-mail
    /EeeBook/EmailVerificationServlet
    ?MyAction=GetRandomNumber
    &eeeBookSN=
    &fwVer=
## 2-3 Response (get challenge)
    <?xml version='1.0' encoding='UTF-8' ?><result>
    <data>58c895411c153df4ab74046c5b39dbac</data>
    </result>
## 2-4 Verify challenge by ldap
    /EeeBook/VerificationServlet
    ?MyAction=VerifyChallenge
    &encryptStr=[blowfishResult]
## 2-5 Verify challenge by e-mail 
    /EeeBook/EmailVerificationServlet
    ?MyAction=VerifyChallenge
    &encryptStr=[blowfishResult]
## 2-6 Result
    <?xml version='1.0' encoding='UTF-8' ?>
    <result><data>true</data></result>
# 3 Smartcard verification (for donation book)
## 3-1 Session Init
    /EeeBook/AuthServlet
    ?MyAction=GetRandomNumber
    &serial=[smartCardSerial]
    &fwVer=
## 3-2 Response
    /EeeBook/AuthServlet
    ?MyAction=VerifyChallenge&
    challengeResponse=[smartCardResponse]
## 3-3 Download
    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &random=
    &MyAction=DownloadFile
    &ldap=
## 3-4 Download complete
    /EeeBook/DownloadServlet
    ?sn=[smartcardSerial]
    &random=
    &MyAction=DownloadComplete
## 3-5 Upload
    /EeeBook/UploadServlet
    field: "sn", [smartcardSerial]
    field: "random"
    [fileToUpload as octet-stream]
## 3-6 Donation rights
    /EeeBook/EeeBook[Disable]EnrollServlet
    ?sn=[smartcardSerial]
    &eeeBookSN=
    &random=

# 4 NFC verification (for donation book)
## 4-1 Session Init
    /EeeBook/VerificationServlet
    ?MyAction=GetRandomNumber
    &ldapId=
    &eeeBookSN=[deviceSerial]
    &fwVer=

## 4-2 Response
    /EeeBook/VerificationServlet
    ?MyAction=VerifyChallenge&
    encryptStr=[blowfishResult]
## 4-3 Download
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadFile
    &ldap=
## 4-4 Download complete
    /EeeBook/DownloadServlet
    ?rfidsn=[rfidUid]
    &encryptStr=
    &MyAction=DownloadComplete
## 4-5 Upload
## 4-6 Donation rights
    /EeeBook/EeeBook[Disable]EnrollServlet
    ?rfidsn=[rfidUid]
    &eeeBookSN=
    &encryptStr=

# 5 Misc
    /EeeBook/ImmediateServlet
    /EeeBook/FontServlet?MyAction=lastModify
    /EeeBook/FontServlet?MyAction=fontsFile

# 6 Tzuchi Feeds
    /EeeBook/ForumServlet?MyAction=forum_list
    /EeeBook/ForumServlet?MyAction=all_forum
    /EeeBook/ForumServlet?MyAction=one_attachment&attachmentId=[guidOfAttachment]
    /EeeBook/ForumServlet?MyAction=add_message
# 7 Bookstore
    /EeeBook/BookServlet?MyAction=root_shelf&Submit=Get+Books
    /EeeBook/BookServlet?MyAction=my_bookcase&Submit=Get+Books
    /EeeBook/BookServlet?MyAction=shared_books&Submit=Get+Shared+Books
    /EeeBook/BookServlet?MyAction=personal_books&Submit=Get+Personal+Books
    /EeeBook/BookServlet?MyAction=books_list
    /EeeBook/BookServlet?MyAction=new_portal    
# 8 Calendar
    /EeeBook/CalendarServlet?MyAction=all_unity
    /EeeBook/CalendarServlet?MyAction=all_ueunity
# 9 Firmware Upgrade
    /InstallerServlet?MyAction=get_firmware_xml_tz902
    /InstallerServlet?MyAction=get_firmware_client_count
    /InstallerServlet?MyAction=get_firmware_patch&Patch=