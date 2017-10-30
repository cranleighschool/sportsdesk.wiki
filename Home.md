Sports Desk
The sports desk displays sports fixtures the school are playing in the style of a match centre.

Data is automatically pushed from the Merlin database on the hour every hour during working hours, except on Saturday when it is every 15 minutes.

Edit
Sync Details

Senior School

To do

Prep School

SQL Server Agent job called Sync_Prep_Sports on cpssql01.cranleigh.org has two steps:

Run Stored Procedure to Sync database
use wget to make a call to http://www.cranprep.org/sync_prep_sports.php
Stored procedure is called CRANLEIGHPREP_Web_Sports_Sync it uses OPENQUERY to “refresh” (delete everything then re-insert) all data in the staging tables (prep_sports_fixtures, prep_sports_fixtures_teams) within the live MySQL database on the www.cranleigh.org server.

Edit
How to change term

Needs to be done at the start of each term. Sports desk knows about weeks 1 - 15, anything before week 1 will be labelled week 0 (e.g. pre term fixtures). Anything after week 15 will remain in week 15.

Login to the Wordpress backend (usually http://siteaddress.org/wp-admin/)
Select Sports Desk → Config
Change the value of Current Term:
1 - Michaelmas
2 - Lent
3 - Summer
Set the value of “Current Term Start Date” to the date of the Sunday before week one. Format is: yyyy-mm-dd e.g. 2012-04-15
Press “Save Changes”, if it has worked the top sentence at the top of the page should read: “Current Week of term is: 1”
If it is also a new school year (e.g. September) change the academic year.
Edit
How to force a sync

Run the stored procedure on cssql01.cranleigh.org:

SQL Server Management Studio → SQL Server Agent → Jobs → Sports Web Sync.
Right click “Start Job at Step…”
Select Step 1
Edit
How to cancel an orphaned fixture

Sometimes when a fixture is cancelled staff delete it from Merlin instead of doing what they should do which is set the fixture status to Cancelled within Merlin.

This obviously breaks the link to the website meaning no further updates to the fixture as possible from Merlin. The instructions below will not work if the fixture still exists in Merlin as it will be reset at the next sync.

To fix this:

Login into the Wordpress admin panel
Navigate to sports desk http://www.cranleigh.org/sports-desk/
Click the problem fixture
From the grey admin bar choose “Edit Post”.
Change the post status (top right) from Scheduled to Pending Review.
Press Update.
Edit
How to change the details of a Venue

To do this:

Login into the Wordpress admin panel
Navigate to pages tab http://www.cranleigh.org/pages/
Click on the venue that you wish to edit
From the grey admin bar choose “Edit”.
Add the new or different details.
Press Update.