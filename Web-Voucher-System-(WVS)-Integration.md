This system will allow users to export a .txt file which is compatible with the DC Superior Court's Web Voucher system.

# Entering, and Editing Voucher Time
Time Entries are where you can enter your time and a service description. If the case is a CJA Matter in DC Superior or DCCA, users will see a Voucher Entry at the bottom of each Time Entry.

> **IMPORTANT**: Only CJA matters will show the Voucher Entry section. If the case is not marked as a CJA case, the Voucher Entries section will not appear.

Users have the option of entering a private note and a separate billing note. This allows users to keep detailed and privileged information in the private notes and create a separate billing description note which is safe to be uploaded and shared with the Web Voucher System.

> **IMPORTANT**: Never include confidential and privileged client information in your CJA billing descriptions. You are not exempt from your ethical obligations to the client just because you must submit the bill to a judge for approval. Never include the content of communications with clients in your billing descriptions. Never include information that may cast the client in a bad light. 

## The Voucher Billing Entry Panel
![image](https://user-images.githubusercontent.com/8951900/200312544-f770a8e7-8d98-4364-acf4-c22a5c787c8d.png)

### Copy Notes
The COPY NOTES button will simply copy your private note entry into the voucher entry field.

### Autobill Descriptions
Autobilling Descriptions are similar to a billing snippet, in that they will automatically add and format the text of the voucher entry field. However, autobilling descriptions are generally longer text entries and will automatically apportion the total time of the time entry into the individual billing time categories. 

For example, if you have a status hearing which took a total time of 0.8 hours, selecting an autobill description will enter a standard description for a status hearing and apportion the total 0.8 hours to individual time categories. Thus, for a status hearing, 10% would go to in-court time, 10% to waiting time, 50% to communication with the prosecutor or client, 20% to reviewing the file (investigation), and the remaining percentage to other.

### Billing Snippets
Billing snippets are small, frequently used billing descriptions. Clicking on a snippet will append the billing snippet text to the end of whatever is currently in the Voucher Entry field.

![image](https://user-images.githubusercontent.com/8951900/200195448-82f23c28-83ca-414a-bccf-70fc748d5b15.png)
>**INFO:** Billing snippets append themselves to the end of the string. Autobill descriptions replace the current string.

>**TIP:** The up and down arrow keys increment and decrement the hours by 0.1.  
>**TIP:** Ctrl + S will save and close the voucher entry you have open.

## Voucher Review Page
The Voucher Review Page lets you review and quickly add, remove, or modify voucher entries. If you have a lot of billing entries to add or modify, the quickest way is to use the Voucher Review Page.

### Standard Review Page
TO DO

### Experimental Review Page
TO DO

### Day's Sum
The "Day's Sum" is the total amount of time billed to the specified date across ALL of your vouchers, not just this voucher. The CourtRobot will caution you if you attempt to bill more than 12 hours to a single date. If you attempt to bill more than 20 hours to a single date the CourtRobot will strongly warn you. 
>**CAUTION:** The CourtRobot can only account for the time you enter in this system. If you change your time entries in the Court's Web Voucher System, the CourtRobot will not account for that change.

# Download the .TXT File
Once you have finished billing a case and are ready to submit your voucher, the system will generate a .txt file compatible with the DC Superior Court's Web Voucher system. This will allow you to use the court's upload system, to upload the .txt file containing your billing entries.

1. When you are ready to submit your voucher to the DC Superior Court, scroll to the bottom of the Voucher Review Page.

1. At the bottom of the page, click the "Download Voucher Text File" button.

1. If you have any errors the system will tell you what errors you need to fix.

1. Once all errors have been fixed, clicking the "Download Voucher Text File" button will show you the following:
> ![image](https://user-images.githubusercontent.com/8951900/200172371-cac68b9c-05ef-4945-8c20-84b85de2f911.png)

8. Set your options
* **Voucher Number**: This is the voucher number given by DC Superior Court. It must exactly match the Court's number.
* **Set Voucher End Date**: This sets the end date range of the voucher.
* **Mark this Voucher as Submitted**: This will change the status of the voucher from Active to Submitted. You should do this unless you have a good reason not to.
* **Create a supplemental voucher (this is not my final payment)**: This option allows you to automatically create a new voucher for the same matter. The new voucher will have a start date, starting the day after the End Date of the voucher you are currently downloading the .txt file for. Use this option when you are submitting an interim voucher or when you otherwise know that you will immediately need another voucher for this case. (If you don't click this now, don't worry. You can always manually create a new voucher on a DC Superior Court matter.)

9. Click "Mark Submitted & Download Text File"

### NOTE: Multiple Entries on the Same Day (Aggregation Behaviour)
Multiple entries on the same day are permitted in the CourtRobot system. The entries will be aggregated for you when uploading to the court's Web Voucher System. The court's Web Voucher System only permits one billing entry per day. The CourtRobot system will concatenate your time entries with a semicolon and add the hours together to turn multiple entries into a single time entry.

> For example:

> `January 1, 2022 'Phone call' 0.1 Communication`  
> `January 1, 2022 'Review discovery' 0.5 Investigation`

> Becomes:

> `January 1, 2022 'Phone call; Review discovery' 0.1 Communication 0.5 Investigation`

# Upload the .TXT File
After downloading the .txt file, you can upload it to the DC Superior Court's Web Voucher System.

## Instructions for Uploading to Court's Web Voucher System
1. Go to the Court's [Web Voucher System](https://www.dccourts.gov/wvs/) (WVS). 
2. Login, and click on the 'UploadBilling' tab located in the top section of the main WVS page, (next to the Help tab).
> ![Inkeduploadbilling](https://user-images.githubusercontent.com/8951900/190485725-dea73c93-a847-483b-8679-f2d70679b221.jpg)

3. Click on Upload Billing Button
> ![image](https://user-images.githubusercontent.com/8951900/190486744-29446f97-3048-4098-801a-d368d1ef5ca7.png)

4. Select the .txt file you downloaded.

5. Click the start button!
> ![image](https://user-images.githubusercontent.com/8951900/207071192-4668dfff-bcfa-4c5e-bd83-f877c963ed6a.png)


## WARNINGS:
### USE CORRECT UPLOAD SYSTEM
Do not use the upload button on the bottom of the manual voucher entry timesheet page. The upload system used by that button does not properly handle files. It is not the actual upload system, but a shallow utility for staging entries. If you use it, it will cause problems.

### POSSIBLE DATA LOSS: Pre-existing Time Entries
When uploading time entries, the WVS will erase pre-existing time if you upload a new time entry with the same voucher number occurring on the same date.  For example, if you have a pre-existing time entry for January 1, 2022, and upload a voucher.txt file with a January 1, 2022 time entry for the same voucher number, the incoming entry will replace the pre-existing entry. Pre-existing time entries that do not occur on the same date as an incoming time entry should remain unaltered.

>**TIP:** Just upload your voucher right before you submit it for the judge's approval. There is no point in uploading your time entries until you are submitting it for billing purposes.

### Upload Errors: "Validation Error, Invalid Date of Service"

If you recieve the "Validation Error, Invalid Date of Servicef" erorr, first, make sure the voucher start and end dates match what appears in the court’s system.

If that doesn’t resolve the issue, there is a known glitch in the court’s system that sometimes rejects time entries on the date of appointment.

To work around this, remove any service entries from the appointment date before uploading. Specifically, delete the lines for the appointment date in the .txt file and try uploading again. Once the upload is accepted, you can manually add the service entry through the court’s interface.

Although you are permitted to bill for time on the appointment date, the upload system occasionally rejects those entries. I have reported this bug to the WVS people, but it has not yet been fixed.


