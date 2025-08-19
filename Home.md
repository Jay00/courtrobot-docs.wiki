**Welcome to the Mybot.Courtrobot-docs wiki!**

The Mybot.Courtrobot.com is a case management app designed for attorneys. The system is designed to assist individual attorneys in managing their cases.

# Getting Started

### Create An Account
To sign up for the CourtRobot system, go to the signup page: [Sign Up Page](https://www.mybot.courtrobot.com/signup)

> **REQUESTING ACCESS**: You may request access by emailing jason@clarkdefense.com. Access to the system will be liberally granted to members of SCTLA or any attorney who is a member of a DC Superior Court panel. Basically, any attorney who must bill through the Web Voucher System for Superior Court and Court of Appeals may request access. (CJA, Juvenile, DCCA, CCAN, Guardianship, etc.). When requesting access, please state which panel(s) you are a member of.

### Logging In
To log into your account, go to the app: [MyBot.CourtRobot](https://mybot.courtrobot.com/)

### Video Tutorials
Video tutorials are available at the 
[CourtRobot.com YouTube channel.](https://www.youtube.com/channel/UCRy-Eah0ME9IHk94XC1HU3Q)


## First Steps
**Schema Overview**  
It may help to understand the system schema. The primary objects are **Clients**. Each **Client** can have multiple **Matters**. **Matters** are individual cases. A **Matter** must always belong to a **Client**. A **Matter** can only belong to one **Client**, but one **Client** may have multiple **Matters**. Most other objects like, Calendar Events, Task Items, and Time Entries will belong to a single Matter.

### 1. Create Your First Client
To get started using the system, first create a new Client.

### 2. Create Your First Matter
Once you have created a new client, you can add a Matter for that Client.
> **IMPORTANT**: You must create a Client before creating a Matter for that Client. All Matters must belong to a Client.

### 3. Add Time Entries
Now that you have created a Matter, you can add time entries to the Running Log of Activities.



# Opt-In Behavior
The system tries to be user-friendly by allowing users to opt-in to features and behaviors without forcing the user to do so. This generally means that when creating new Clients and Matters you can enter as little or as much information as you want. However, by adding more information, you will opt-in to helpful features and benefits.

### Examples of Opt-In Features:
1. YRA Alerts: If you would like to receive alerts and information about a client's Youth Rehabilitation Act eligibility, you will need to enter the client's DOB information.
1. Document Generation: The system has the ability to create common documents for you. So for example, the system can generate Praecipes. If you have set the Case Number correctly, it will appear on the Praecipe correctly. If you added the charges to the case, the Praecipe will include the correct charges. Also, if the case is marked "CJA" then it will generate a CJA praecipe. If the case is not marked CJA, the system will generate a "Retained" praecipe. 
If you generate a jail entry form, and you have set your client's DCDC number, it will appear on the form. You should never have to re-enter information that already exists somewhere in the system!
1. Automatic Voucher Creation: When you set the correct appointment date on a new Matter, if the matter is a CJA Matter, the system will automatically create a new voucher with the correct appointment date for you.
1. Automatic Time Entries for Hearings: By setting the correct Case Number, Jurisdiction (DC Superior), and Matter Type (Criminal), you will opt into automatic Time Entries for DC Superior Court hearings.
1. Automatic Time Entries for Document Filings:
1. Prior Convictions: If you enter your client's criminal history information, the system will provide information about the convictions, such as whether the convictions are impeachable in Superior Court or in Federal Court, whether the convictions have lapsed, and whether they have been revived. (Full criminal history score calculation is being worked on).
1. Charge Details: By setting the correct dates in the Charging details, you will get accurate calculations concerning a client's YRA eligibility, and you will see additional relative date information. (Useful for tracking 100-day clocks and 9-month indictment deadlines)
1. Sentencing Guideline Range: To see your client's sentencing guideline range, enter the information from the charging document in the Charges section of the Matter.

# Errors, Bugs, and Enhancements
**Bugs**  
If you run into a problem or error, please create a new issue in this repository and label it “bug.”

**Enhancements**  
If you want to request a small enhancement or minor change in behavior, please open a new issue and label it an “enhancement.”

**Feature Requests**  
If you wish to request a whole new feature, system, or integration, please open a new issue and label it a “feature request.”
