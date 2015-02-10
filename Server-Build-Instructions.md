***
Gradle
***
1. Install gradle
2. git clone this repository
3. Change into directory 'extrusionFinder/server'
4. Run 'gradle jettyRunWar'. This downloads all project dependencies and builds a war, then runs the war in an embedded Jetty server on port 8080.
5. Visit http://localhost:8080/extrusionFinder/rest/MatchServlet/matches?image=BASE64 in a web browser and some JSON should be displayed. 

***
MongoDB
***
1. Install MongoDB
2. Follow the setup instructions for your system at http://docs.mongodb.org/manual/
3. Run 'mongod' to start the MongoDB server