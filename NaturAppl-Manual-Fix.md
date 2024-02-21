The following page lists different ways in which you can try to fix issues with your NaturAppl version. Please contact Danmarks Miljøportal to find out which ones you should try. 

# Finding the NaturAppl data folder

Find your NaturAppl folder on your database as follows.
* Look for appdata folder: https://www.freecodecamp.org/news/appdata-where-to-find-the-appdata-folder-in-windows-10/
* Navigate to the folder: AppData\Roaming\NaturApplProd 3.0
* You should see something similar to the following:

![image](https://github.com/danmarksmiljoeportal/natur/assets/33823923/9c609999-5b3c-49a1-a8c5-c3bac8d8a7e4)

1] the folders with a "GUID" (32 character string of letters and numbers) are individual user folders; i.e. when you log in you can have more users on the same NaturAppl version and each user will have his or her own folder with data
2] UserMetadata.xml folder contains information about the users who are using NaturAppl on the PC.

# Finding a specific user's data folder

When you have more user folders in you appdata folder, you may need to find out which folder belongs to which user.
To do this you must open the UserMetadata.xml file. This you can open with fx the Notepad application.
![image](https://github.com/danmarksmiljoeportal/natur/assets/33823923/fdb3ac8c-4e5f-4a43-a1b6-0ab819c11375)
Each user you have registered has its own section; look for each user as shown above.
Inside a section you can find all necessary information like:
* What roles did the user have the last time he logged in to NaturAppl.
* If you have multiple data folders, which one belongs to a specific user.
* What CVR abd email did the user have when he logged in.
The above information might be vital to know when solving issues.

# Fix Method 1 - Reset metadata for a specific user

1. Close down you NaturAppl
2. Open the data folder of the user you need to reset metadata for (see instructions above)
3. Delete the folder called Metadata.db

![image](https://github.com/danmarksmiljoeportal/natur/assets/33823923/9b6024af-dbe3-4212-8dc7-bd72ebce728a)

# Fix Method 2 - Remove all data of a specific user

WARNING: Only use this if you do not have any non committed data for that user!
1. Close down you NaturAppl
2. Find the data folder of the user you need to remove
3. Delete the folder

![image](https://github.com/danmarksmiljoeportal/natur/assets/33823923/47f46913-a038-45cd-bc6b-0da175b0f2be)

# Fix Method 3 - Fix the 'IsAlternative' issue

1. Download SQLite: https://www.sqlite.org/download.html
2. Use SQLite to open the NaturData.db database of a specific user (see above how to find user's data folder)
![image](https://github.com/danmarksmiljoeportal/natur/assets/33823923/98867961-c4dc-44fe-b7cc-f10f62a459ad)
3. Run the following script from the "Execute SQL" tab.

![image](https://github.com/danmarksmiljoeportal/natur/assets/33823923/770fc6c2-840b-48b8-974f-e28d58f8afd1)

Script to insert:

`ALTER TABLE [AktivitetStruktur] ADD [IsAlternative] bit NULL;
UPDATE [AktivitetStruktur] SET [StatusKode] = 20 WHERE [StatusKode] = 10;`
 