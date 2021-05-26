Welcome to the GmailToDrive wiki!
Create new google spreadsheet and add scripts to it.
Create two sheets inside spreadsheet. 
One called "SettingsAndRunningValues":

Example values

![](https://i.imgur.com/adiSnHD.png)

* SheetTransName	Trans
* labelNameToDoSearchIn	aaaLargeEmails
* assignLabelForArchived	aaattachments_archivedtodrive
* emailSizeInBytesToArchive	1048576
* saveAsSeparateAttachments	TRUE
* duplicateMessageWithoutAttachments	TRUE
* moveMessageToTrash	TRUE
* donotExecute	FALSE
* saveAsSeparateEmlFiles	FALSE
* logToSpreadsheet	TRUE
* DateTimeFormat	yyyy-MM-dd HH:mm:ss
* TimeZone	Europe/Vilnius

Go to gmail and create two labels aaaLargeEmails and aaattachments_archivedtodrive
Assign all larger conversations to aaaLargeEmails. For example search for conversations (threads) larger than 15MB: size:15000000

Then on a spreadsheet click GmailToDrive->Run GmailToDrive:
![](https://i.imgur.com/HZTDmRx.png)

Results from sheets perspective:
![](https://i.imgur.com/4lFF9ow.png)

Results from google drive, where GMailToDrive spreadsheet is located:
![](https://i.imgur.com/pLRYWPi.png)

Conversatin (thread) Folder contents:
![](https://i.imgur.com/guWm0aK.png)