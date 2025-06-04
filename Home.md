I wasn't interested in building a full ords.jar functionality. We have used pl/sql web toolkit for 20 years or so. We were on a path to upgrade our servers and couldn't install the older version of mod_plsql. Oracle had deprecated it in the 11g release. I needed a solution to be able to continue using the existing code.

There are a few solutions out there, but any one required modification to run my code. Many were overly complicated for my taste. I prefer a simple approach and highly readable code.

For the last few years, we set up a reverse proxy to handle tls. This has extended the life of our old web server, but now I'm back on this again. Eventually we will have to put the old web server to bed. We've extended the functionality of our apps. Getting end to end access from the browser to the database opens up so much we can do. I now see and can modify the plsql block that is run for each request and can modify it to suit my needs. 

One big issue I faced was in plsql index by table bind variables. I evolved a pattern to write my plsql packages. I should have declared any plsql index by table variable to be of the same type such as owa.vc_arr. Instead I declared a local type in each package always named the same. names_arr is a table of varchar2(30) and values_arr is a table of varchar2(4000). You have to know the varchar2 length in order to bind the plsql index by table, so I query the user_arguments data dictionary table. That info allows me to decide if I'm binding a string or a plsql index by table as well as the varchar length.

Dad configuration needed work. I created a Dad class with a simple constructor and getter methods. I introduced connection pooling that has a collection of Dads. The code is pretty simple to initialize the collection even with a good number of Dads. Since I change Dads so seldom, I'm not sure if I'll try to manage from a config file or go further to create screens to manage the Dads.

I always used a table called images for file uploads, so my code does not include that as far as the dad configuration. I also always assume a path of docs for file fetches.

I'm working on file upload where the parameters are sent as an array of names and an array of values. The issue here is the uploaded value includes the filename and the blob. After insert into the images table, I need to modify the filename since it's the primary key and must be unique. You can't change the values in the request object.

The normal way to access parameters is by name. For each name you get the array of values. Then, if I get a multipart file upload value, I can't easily tell which value is the array needs to change. I think I have a solution in place, but have to wait to test. I haven't gotten a chance to test this yet. We do a lot more file uploads now than we used to.

Changes:
20250603 - moved this to use the newest libraries possible and deploy on tomcat 10. There were a few issues to make this happen. I upgraded the project to maven and got it configured properly. Moved to jdk 11 and jakarta servlet for tomcat 10. Fixed an issue determining the dad and procedure being called. We hadn't set up the development environment for this, so I was working on it in a local vm without a database. I should be moving it today and giving a solid test.

20250521 - Some urls were getting cut off on redirects. It turns out owa.get_page returns a pl table of varchar2(256). Since the url is longer, it gets broken into multiple lines. I changed the code to search the headers for a location header. If found, it sets isRedirect to true and starts building the url. After this, if isRedirect is true, it handles the redirect. Otherwise, it handles the page as usual.

20250520 - File upload was not checking if a file was uploaded before inserting it in the images table. I modified the code to check the size of the file and only saved it and gave it a filename if it was greater than 0.

20250515 - Moved exception handling to show an error page with the exception message where it occurred. The Controller servlet calls initialSetup. If it returns true, it then calls setParameters. If it returns true, it calls showPage. If any return false, it calls myErrorResponse that shows a white page of death style page showing the error. If any error occurs, it gets saved to the database (other than in initialSetup). If not debuggings, shows a pretty error page instead.

20250507 - changed the procedure call in the script to call schema.package.procedure(params). I wanted on only allow executing locally owned packages. If the user had been granted other schema objects, this would stop them from calling them from a browser.

20250507 - Overloaded procedures for me tend to share a few parameters and have a few different. When querying user_arguments to get the data type, a select into could fetch more than one record, but they were all the same type. I added a distinct to the select to handle this. Honestly, I couldn't find one to test, but the select distinct would have fixed it and hos no noticeable impact otherwise.

20250507 - on a few pages, parameters were passed for an index by table in mixed case - some were upper case and some lower case. This caused the script created to call the procedure with the named parameter twice. When I defined a key for parameters, I did a toLowerCase() to ensure it didn't duplicate the parameter.

20250507 - tested image uploads. My previous note stated I added a change, but hadn't tested it. I works quite well.

20250506 - created a debugging error page. The code was simply adding a severe log entry to the server logs and then passing the stack trace and a server error. I no longer throw the server error. Instead, have a variable set that I can check and when true, I show my new debugging error page. If not set, it's meant to show a pretty error page. I haven't created that pretty error page yet. We always used the white page of death from the mod_plsql, so we'll just be using my new debugging error page for now.

20250506 - created a class Dad. Created a collect of Dads in ConnectionPool and populated them on initialize. When a new Connection is requested from a dad that hasn't been initialized, it looks up the dad from the collection and uses it to create the PoolDataSource

20250506 - handled 2 new index by table datatypes used by manually defining the varchar2 length.

20250506 - added dad_name to the headers since my code pulls that from the cgi_env and uses it occasionally in my plsql code.

