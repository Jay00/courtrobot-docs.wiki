Once you have finished billing a case and are ready to submit your voucher, the system will generate a .txt file compatible with the DC Superior Court's Web Voucher system. This will allow you to use the court's upload system, to upload the .txt file containing your billing entries.

1. When you are ready to submit your voucher, go to the [Vouchers Page](https://mybot.courtrobot.com/vouchers).

1. On the Vouchers pages, you can click on the "Review" button for the voucher you wish to work on.
> ![image](https://user-images.githubusercontent.com/8951900/200172168-57e3723e-e03c-484f-95b3-b828ef080c87.png)


3. After clicking "Review" you will be on Voucher Review Page. Here you can enter in additional services and time and correct errors. Errors will be highlighted in red.

1. When you have eliminated all errors and addressed any warnings you wish to address, scroll to the bottom of the Voucher Review Page.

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
1. Follow the instructions for uploading this .txt file.


### NOTE: Multiple Entries on the Same Day (Aggregation Behaviour)
Multiple entries on the same day are permitted in the CourtRobot system. The entries will be aggregated for you when uploading to the court's Web Voucher System. The court's Web Voucher System only permits one billing entry per day. The CourtRobot system will concatenate your time entries with a semicolon and add the hours together to turn multiple entries into a single time entry.

For example:

`January 1, 2022 'Phone call' 0.1 Communication`

And

`January 1, 2022 'Review discovery' 0.5 Investigation`

Becomes:

`January 1, 2022 'Phone call; Review discovery' 0.1 Communication 0.5 Investigation`




