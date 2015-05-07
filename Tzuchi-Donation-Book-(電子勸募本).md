## 測試帳號


## 新用途項目
功德會、慈善、國際、教育、醫療、人文、檀施 (the preferred order)
## 新舊用途對照表 
    新用途　舊用途　代碼　所屬志業體
    功德會　慈善　　 1　　　功德會 
    慈善　　慈善*　 22　　　慈善基金會  
    國際　　國際　　21　　　慈善基金會  
    人文　　人文　　30　　　人文基金會  
    檀施　　檀施　　31　　　人文基金會  
    醫療　　無　　　24　　　醫療法人  
    教育　　無　　　25　　　學校法人  
    無　　　建設　　20　　　慈善基金會


## Code
### Address Verifier
在顯示會員資料時，地址是被隱藏的。必須輸入原先設定的地址密碼後，才會顯示。
main form中有設定地址密碼的功能，設定密碼必須連上慈濟伺服器，驗證則不需要。

## TdbBook
tdb.cpp為所有資料存取的程式碼，存在檔案中的資料可分為：
* TdbBook 委員資料
* TdbFamily 戶資料（又稱"頁"，因在紙本勸募本每頁為一戶）
* TdbMember 會員資料：每一戶下會有若干會員
* TdbDonation 長期捐款資料：慈濟捐款分為長期、隨喜和專案三種，長期是固定期間收，隨喜則不固定，專案則是特定用途（多半是災難）
* TdbOneDonation 隨喜捐款資料
* TdbModify 異動資料，每一個資料變更的動作，都要產生一筆異動資料記錄，供勸募人員比對
* TdbDiff (???)
* TdbFamilyPhone 每一戶的電話，因一戶可有多筆資料，故TdbFmailyPhone以multimap方式儲存

簡言之，勸募本就是以上這些資料的各種 model/view 的組合，包含統計、搜尋、修改等功能。

## Monthly Routine
勸募本每個月要做一個下載上傳的動作。上傳指的是把本月輸入的資料上傳到server，上傳後資料就不可再更改(Tdb會有一個upload status flag)。等到勸募人員對完帳後，下個月要勸募前要先下載一次。這個下載的動作會清掉目前所有的資料，並以下載的資料為主（包括所有捐款記錄以及會員資料）。

下載的檔案是一個簡單的文字檔，以,分隔欄位，tdb.cpp將之匯入後，會根據其中的header line切成不同的.db檔。每個.db檔都用blowfish加密。

## Download/Upload
勸募本再下載與上傳時都需經過晶片卡(900/901)或NFC卡的驗證(902)。晶片卡中有一個加密程式，server端給一個challenge，程式會把這個challenge送進晶片卡加密，得到一個response。再把這個response送回server端，server端有一個對應的解密程式，response解密後如果等於challenge，就判斷使用者使用的是正確的慈濟晶片卡。在902因NFC卡沒有這功能，故用一個blowfish加密來取代晶片上的applet。

詳細範例可參考 TzuchiVerificationTest。