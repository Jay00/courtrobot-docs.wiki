# Instructions for Uploading to DC Superior Court's Web Voucher System
1. Go to the Court's [Web Voucher System](https://www.dccourts.gov/wvs/) (WVS). 
1. Login, and click on the 'UploadBilling' tab located in the top section of the main WVS page, (next to the Help tab). 
1. Upload the .txt file you downloaded. 
1. Click the insert icon. You are done!

## CAUTION:
*Do not use the upload button on the bottom of the manual voucher entry timesheet page. The upload system used by that button does not properly handle files. It is not the actual upload system, but a shallow utility for staging entries. If you use it, it will cause problems.

![alt text](https://github.com/[username]/[reponame]/blob/[branch]/image.jpg?raw=true)


*Waiting Time Comments: The Court's implementation of the waiting time comments requirement is inconsistent, at best. Uploading your time via the "UploadBilling" tab bypasses checks for waiting time comments. As a result, if you use this system, you can skip wait time comments all together, if you want.

# Dealing with Possible Errors

## Date Range Errors

*Known Issue: The Court appears to have improperly handled some date calculations. As a result, the Court's Web Voucher System does not properly calculate the 120 day time limit, and will require 120 day letters for vouchers not actually past the limit. I suspect the Court failed to account for timezone differences between the server and javascript client.