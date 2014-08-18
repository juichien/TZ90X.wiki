## API flow
1. Login into Tzuchi services (see Tzuchi Verification)
2. Get list of forums
3. Update individual forum or all forums
4. Download attachments
5. (option) Upload a message (with an attachment)

## Server-side API

    (Get) /EeeBook/ForumServlet?MyAction=forum_list
    (Get) /EeeBook/ForumServlet?MyAction=all_forum&lastupdate=20130925
    (Get) /EeeBook/ForumServlet?MyAction=one_forum&forumId=[GUID]&lastupdate=20130925
    (Get) /EeeBook/ForumServlet?MyAction=one_attachment&attachmentId=[GUID]
    (Post)/EeeBook/ForumServlet?MyAction=add_message

* GUID example: 8a81958b3e75ddfb013e829ede10213a
* lastupdate argument in all_forum & one_forum is optional

### list of fields in add_message:
    formPost->addField("forumId", g_TzuchiFeeds.currentChannel().uuid);
    formPost->addField("title", f->title());
    formPost->addField("message", f->message());
    formPost->addField("attachmentName", QFileInfo(f->filename).fileName());
    formPost->addField("attachmentFormat",f->filename.mid( f->filename.lastIndexOf(".")+1 ));
    formPost->addFile(QFileInfo(f->filename).fileName(), f->filename, "application/octet-stream");
