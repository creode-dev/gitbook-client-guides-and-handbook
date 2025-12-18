# Dev - Manually Combine Order Files

The UK and AUS site both create order files of the same name. Quadrant cannot process multiple files on the same day so we combine the previous days files. There is an automated process that runs on a cron every day, however if this doesn't run then the files need to be manually combined and uploaded to the Quadrant FTP before 11am. If the files need to be manually combined on Monday morning for the weekend orders, then keep each day separate so Spectator can track what day the order was placed on.\
The order files are .txt files and each piece of data must start at an exact position within the file so it's really important that the steps below are followed exactly.<br>

1. Download the UK & AUS order files using FileZilla from /content/uploads/order (U36ddmmyy\_header.txt)
2. Open the UK and AUS order files in [Sublime Text](https://www.sublimetext.com/) (use this tool as it easily shows you which country the file is from in the filename tab, how many orders there are and also encodes the file correctly)
3. In the AUS file, place your cursor in the position immediately before the order count number (i.e. 9100000055) and then copy everything between that point and the very first position in the file (N.B. starting before the order count number ensures that invisible carriage returns are also copied)
4. Open the UK file, place your cursor immediately before the order count number and paste the AUS data in
5. Update the order count number to include the number of AUS orders pasted in
6. Go to View > Line endings > check that the encoding type is Windows
7. File > Save as > U36ddmmyy.txt (remove the \_header from the filename)
8. Upload to the Creode client FTP for Spectator (search for Shared-client-spectator-ftp in LastPass) and get approval from Gladys that it can be sent to Quadrant
9. Upload the file to the Quadrant FTP (search for Live - sFTP - Order Files in LastPass) and send Kirsty/John at Quadrant an email to let them know let Gladys or Tom at Spectator know that it's done.

<figure><img src="../../.gitbook/assets/B7bNunEaiIMwuqDEVrvtJH63GBuvEa0G7NVNhPKQ.png" alt=""><figcaption></figcaption></figure>
