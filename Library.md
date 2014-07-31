#import tag
* File path /media/storage/Internal/book/_tagRecord
* It's created by browser3

#book metadata & cover
* Create by eeeparser
* Cover path /media/storage/Internal/cover
* parse flow(two parse)
 * At the first time, library only parse books that exists in our database. At the second time, library send books that don't exists in our database to eeeparser to get metadata.
 * Good:the first parse spend just little time, so library can show content quickly.
 * Bad:increase the complex of the program.

#create cover
use method 2
![](http://i.imgur.com/UaPUEwm.png)