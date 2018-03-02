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
1. Grabs current user 
