# Instructions for Uploading to DC Superior Court's Web Voucher System
### 1. Go to the Court's [Web Voucher System](https://www.dccourts.gov/wvs/) (WVS). 
### 2. Login, and click on the 'UploadBilling' tab located in the top section of the main WVS page, (next to the Help tab).
![Inkeduploadbilling](https://user-images.githubusercontent.com/8951900/190485725-dea73c93-a847-483b-8679-f2d70679b221.jpg)

### 3. Click on Upload Billing Button
![image](https://user-images.githubusercontent.com/8951900/190486744-29446f97-3048-4098-801a-d368d1ef5ca7.png)

### 4. Select the .txt file you downloaded.

### 5. Click the insert icon!
![image](https://user-images.githubusercontent.com/8951900/190487741-7f59ee4c-06ba-4bf6-a6fb-d1046b20d86a.png)




***
## Warning:
* Do not use the upload button on the bottom of the manual voucher entry timesheet page. The upload system used by that button does not properly handle files. It is not the actual upload system, but a shallow utility for staging entries. If you use it, it will cause problems.




# Waiting Time Comments
The Court's implementation of the waiting time comments requirement is inconsistent, at best. Uploading your time via the "UploadBilling" tab bypasses checks for waiting time comments. As a result, if you use this system, you can skip wait time comments all together, if you want.

# Pre-existing Time Entries
When uploading time entries, the WVS will erase pre-existing time if you upload a new time entry occurring on the same date.  For example, if you have a pre-existing time entry for January 1, 2022, and upload a voucher.txt file with a January 1, 2022 time entry, the incoming entry will replace the pre-existing entry.

Pre-existing time entries that do not occur on the same date as an incoming time entry should remain unaltered.

# Dealing with Possible Errors

## Date Errors

*Known Issue: The Court appears to have improperly handled some date calculations. As a result, the Court's Web Voucher System does not properly calculate the 120 day time limit, and will require 120 day letters for vouchers not actually past the limit. I suspect the Court failed to account for timezone differences between the server and javascript client.