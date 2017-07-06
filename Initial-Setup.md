1) download scala here https://www.scala-lang.org/download/.  make sure that you follow the instructions and get to the point where you can open up the command line, type the word "scala" in, and start typing 2+2 and getting a response.

2) download h2 here http://www.h2database.com/html/main.html

3) pull down the project from git: https://github.com/smatt989/travel

4) to start the server for the first time:
    a) navigate to the root directory, type in "./sbt gen-idea"
    b) type in jetty:start. after a few seconds of compiling it will say something like: "Started @15180ms"
    c) open up a web browser.  to set up the db go to the following URL:
        http://localhost:8080/db/create-tables (creates the tables in an H2 db)
d) at this point can be a useful time to try to make a new user in the application. Make a POST request to http://localhost:8080/users/create and pass in the appropriate headers:
email: thomas.weng11@gmail.com
password: some_sneaky_password
you should get a user object back. You can see all the users you have created by going to http://localhost:8080/users in your browser

5) to start the server in the future, go to the root directory, type in "./sbt", then type in "jetty:start"

6) the front end code is all in /src/main/webapp

7) if you are interested, the backend code is all in src/main/scala/com/example/app

8) you can run the front end app as it's own thing completely by navigating to webapp/front-end and then using webpack-dev-server (will want to use a different port than 8080).  this will use /dist/index.html as the entry point.

9) alternatively, when the server is running, it is also serving up the web application.  here the entry point is actually in /src/main/scala/com/example/app/Routes/AppRoutes.scala line 10 (where it generates an html template identical to the index.html file mentioned above)

10) a big bummer about using the web application served up by the server is that it requires a recompile of the scala every time there is a change, which takes around 30 seconds per change.  as a result, the way i have been working that i highly recommend is to start the server up like i mention above, and then navigate to the webapp and run it using webpack-dev-server as it's own server that can talk to the running backend server.
