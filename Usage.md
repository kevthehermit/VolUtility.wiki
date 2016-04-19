Basic Configuration and Usage

**Table of Contents**

- [Sessions](Usage#session)
- [Clean DB](Usage#clean-db)



## Sessions
VolUtility operates on the principal of sessions. Each memory image has its own session that is used to track all the plugin results and associated data. 
These sessions are persisted in a database and so can be resumed at a later stage. 
The memory image **MUST** be on the same host that is running VolUtility. There is no capability to upload via the web panel.
There is no limit to the number of sessions that can be stored. This is limited by your own storage requirements. 

### Creation
To create a session navigate to the home page and click the New + Button 

Enter the following details.
- Title
- Path to Image file
- Select the profile if known else leave on AutoDetect
- Enter a Description (Optional)

Click submit. Once the image is validated the loading screen will close and the page will refresh automatically.

There is no GUI method to modify the Session yet. This can be achieved directly in the DB.

## Clean Database
**Warning**
This will remove all data from your database without confirmation. Make sure this is what you want to achieve.

from a terminal window run the following commands.

     $ mongo
     > use voldb
     > db.dropDatabase()
     { "dropped" : "voldb", "ok" : 1 }
     > use voldbfs
     > db.dropDatabase()
     { "dropped" : "voldbfs", "ok" : 1 }
     exit
     
Reloading the volutility web page should show all the sessions have been removed. 

        