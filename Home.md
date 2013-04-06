This is the blog I've been writing over about 4 years. If you want to toy with it, here's what you need (aside from the code):

1. PostgreSQL database.
2. JDK 7 + Java EE 6.
3. Glassfish 3 Full Profile. (due to use of EJB timers)
4. [Jython](http://www.jython.org/), [PostgreSQL JDBC](http://jdbc.postgresql.org/), and [scrypt](http://www.jarvana.com/jarvana/archive-details/com/lambdaworks/scrypt/1.3.1/scrypt-1.3.1.jar) jars. 

This was coded on Linux with Netbeans, but that shouldn't matter much.

1. Set up a PostgreSQL database and user. Log in as that user, and run the sql scripts. Here's some notes about the toiletInsertKVs:
 1.	thisURL tells the site the url of itself. If this is wrong, every link on the site will be broken!
 2.	page_redirect will direct all your visitors to another place, for example, setting it to http://google.com will direct all your users to Google. Blank will disable.
 3.	page_title and page_tagline should be self-explanatory.
 4.	site_backup is the directory that the blog will try to back itself up to every morning at 1am. Will dump all articles, comments, and content. Make sure to have other copies of this, though.
 5.	**admin_* controls the /riddle.jsp. All of these except admin_door control the passwords that lead you to administration parts. Which one of these you type in determines what page is displayed. These are scrypt hashed passwords. You will NEED to change these, because I'm sure as hell not going to tell you what they are. I have written and included a small app (libWebsiteTools.CalculateScryptApp) that prompts for passwords and gives scrypt hashes.**
 6.	coroner_* are error messages. Most map to HTTP error codes, but a few are internal errors.
 7.	page_* are bits of stuff scattered around the page. You will find these keys referred to in the jsp files, like toilet/WEB-INFhead.jspf, home.jsp, foot.jspf.
 8.	spruce_* is your favorite friend.
 9.	rss_* are bits of text in the RSS feeds.
2. Find your Glassfish domains folder. Put the PostgreSQL JDBC jar in the lib directory.
3. Start Glassfish and open the admin console. Should be something like http://localhost:4848/
 1.	Resources > JDBC > JDBC Connection Pools. Create new. 
 2.	Pool Name toiletPU, type javax.sql.DataSource, vendor Postgresql. Next. 
 3.	Scroll all the way down to Additional Properties. Fill in User, Password, DatabaseName with appropriate info. Finish. 
 4.	Reopen and Ping. Should succeed if everything is good!
 5.	Resources > JDBC > JDBC Resources. Create new.
 6.	JNDI Name toiletPS, poolname toiletPU. Click OK.
 7. Build the war, and go to Applications and deploy it.
4. Point your browser to http://localhost:8080/toilet/riddle.jsp
5. Enter the admin_import password. Upload toiletBlogEngine20130401.zip and the magic words is the admin_magicwords password.