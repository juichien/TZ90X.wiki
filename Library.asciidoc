#import tag
* File path /media/storage/Internal/book/_tagRecord
* It's created by browser3

#book metadata & cover
* Create by eeeparser
* Cover path /media/storage/Internal/cover

#create cover
產生封面時機
* Book loading階段，Eeeparser同時parse書名作者也產生封面	
Good
1.	只要在Eeeparser產生一次book物件便得到所有資料，節省了資源和時間。
2.	情境簡單。	
Bad
1.	需要最久的時間書本才會全部加入書庫
2.	無法針對使用者目前看到的書目優先產生。
3.	產生封面時間集中，這段時間使用會覺得機器緩慢。
