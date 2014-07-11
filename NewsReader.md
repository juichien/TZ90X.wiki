#database
* save in /media/storage/Internal/news
* index.txt , newstoday.txt, UnreadCount.txt and *.xml
* index.txt and newstoday.txt are the save basic information of channels.
* UnreadCount.txt only use in TZ-900
* *.xml record news of each channels.

#interactive
* homepage call loadHomePageChannels in the global.cpp to get news to show.
* Eeeserver communicate with NewsReader by using QCopChannel("NewsReader") in the rsslisting.cpp.
 * "update" means download news.
 * "open" means open the lastest news of a specific channel.