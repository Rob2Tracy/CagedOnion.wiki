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

