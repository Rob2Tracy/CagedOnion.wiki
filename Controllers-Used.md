Controller: 
ImageUploadController

Methods:
imageUploadPost

1. Grabs userinput.
2. Validates that userinput against a set of rules.
3. Puts that userinput into sessions. 
4. Grabs image paths.
5. Displays next page with userinput.  

Controller: 
GarbageDisposal

Methods:    
turnOn
1. Grabs user id.
2. Matches it with listings in database and returns ones that do.
3. Grabs how mnay listing have been returned.
4. Moves onto garbageDisposal view and sends variables to view too.

dump(Request $request)
1. Grabs user id.
2. Grabs userinput which, is what listings ids that the user wants to delete.
3. Grabs listings the the user created.
4. Takes the listings id's that the user wants deleted and puts them into an array.
5. If the listing ids that the user wants deleted is found when compared to the ones pulled from the listings database the users created. Then it is deleted.

Controller:    
homeDirectory

Methods:    

updatingHomePage(Request $request)
1. Grabs front page updates that are stored in the marketUpdate table.
2. The table starts storing the front page text from 0. So, in order to grab the most recent entry we count how many entries are int he marketUpdate table and minus it by 1.
3. Checks to make sure database is running by connecting to it.
4. Sends front page text and status to the next view cagedOnion.

Controllers:    
listingMake

Methods:    
send
1. Grabs sessions.
2. Sends cookedCarrot view.

Controllers:    
panelAccess

Methods:    
papersPlease
1. Grabs the user id of the logged in user.
2. If the user id matches the one of the admin of the page you move onto the admin panel.  
3. If there isn't a match a user gets thrown back to the home page.

loadListings    
1. Runs papersPlease method
2. Loads the entire listing from the marketListing database.
3. Returns listingApprove view where the admin can approve listings.

updateListings
1. Runs papersPlease method.
2. Grabs listings ids and puts them into an array.
3. Changes ok value in a table in a row in marketListings table.

deleteListings    
1. Runs paperPlease method.
2. Grab listings from table marketListings.
3. Sends listings to views that then display them.

deleteListingsNow(Request $request)
1. Runs paperPlease method.
2. Grabs entered listing ids to be deleted .
3. Put listings ids into mysql delete statement.
4. Sends admin panel view.

frontPanel(Request $request)
1. Runs paperPlease method.
2. Grabs userinput.
3. Sends userinput into marketUpdate.
4. Sends admin panel view.