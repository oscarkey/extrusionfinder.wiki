To populate the database with extrusion parts, the part sourcer needs to be run.
To do that, the following needs to be configured:

1. Configuration class needs to have set the following options:
   *  DEFAULT_DATABASE_NAME. Contains the name of the database to save the parts in. Note that this database will be cleared upon running the Part Sourcer.
   *  CRAWL_STORAGE_FOLDER. Contains the path name of the directory where intermediate data is stored while crawling.
   *  MAX_CRAWL_DEPTH. The max recursive depth of links crawled through. Default is 5.
   *  MAX_CRAWL_PAGES. The max number of pages visited per manufacturer website. Default is -1, ie. unbounded.

2. Manufacturers class needs to have initialised the crawlers for the manufacturers. This class also specifies the unique manufacturer identifiers. (at some point this might be useful to keep in the database).

3. Build the project using the command

    gradle jar

4. There should now be a jar file called build/libs/crawler.jar (the metadata of the jar can be configured in build.gradle). Executing it will clear the database, then crawl through the manufacturers' websites to collect information about extrusion parts and save them to the database. It might take a while depending on the config settings (e.g. for Seagate Plastics with unbounded number of pages visited, it takes about 30 minutes). Execute it with the commmand

    java -jar build/libs/crawler.jar



5. You can check the contents of the database using MongoDB's interface options.