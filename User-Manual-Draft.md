## 1.0 Introduction

#### 1.1 Overview

EasyAuth is a desktop application that helps you authenticate with a website or online service that uses two-factor authentication.  EasyAuth stores the secret keys that websites provide when you enroll in two-factor authentication and then generates the one-time passcodes that you use to verify your identity. 

<!--Data flow diagram goes here -->

Two-factor authentication has two phases:  

1. Setup - enabling the use of secret keys
2. Authentication - verifying your identity during login with the use of a one-time passcode.

EasyAuth helps with step 1 by scanning the QR code that website provides during setup and saving the secret key in an encrypted file called the "vault."  

EasyAuth helps with step 2 by generating a time-base one-time passcode (TOTP) that you paste into the verification page during login.

#### 1.2 Key Features

EasyAuth simplifies two-factor authentication in two ways.  During setup EasyAuth automatically scans the QR code and retrieves the secret key.  It's not necessary to use your phone's camera to manually scan the QR code.  During authentication you simply click the TOTP to copy it and then paste it into the website. You don't have to get our your phone to read a text messages or check your email for a verification code. Quick and hassle-free. 

 - Stores your secret keys encrypted in a vault on your local machine (doesn't rely on third- party cloud services).
 - Automatically finds QR codes displayed on the screen.  No need to scan QR codes with your phone.
 - QR codes can be read from an image file.
 - Generates Time-based One-time Passwords from your secret keys.
 - Accounts are displayed in a scrollable list with a search feature.
 - The list can be sorted alphabetically, by usage frequency, or by most recently used.
 - The list can be manually reordered to achieve a custom ordering. 
 - Vault entries can be displayed as QR codes for migration to other applications.
 - Export and Import vault to plain-text JSON file or otpauth URI format.
 - Familiar easy-to-navigate desktop GUI.
 - Automatically finds favicons for many sites that offer TOTP verification.
 - GUI includes light and dark themes.
 - Preferences dialog has useful customization settings.

#### 1.3 System Requirements

1. Linux OS
2. Python 3.5+

## 2.0 Getting Started

#### 2.1 Installation

Simply download a binary executable file from the Releases page.

#### 2.3 User Interface Overview

When you launch EasyAuth the main window appears.

At the top is the menu bar. 
Below the menu bar is a toolbar with a button for adding an account, a search fields, and a countdown timer.
The countdown timer refreshes the passcodes every thirty seconds.  

The central area of the window is the list of accounts you have stored in your vault. 
Each row displays the name of the website and the email address or username that identifies you on that site. 
On the right side of the display is a button with the time-based one-time password (TOTP) in blue.
Clicking on the passcode copies it to the clipboard.

#### 2.4 Menu structure

2.4.1 File menu

- Add Account - Create a new entry in your vault.
- Export / Import - Export your vault to a plain-text file or import a file into your vault.
- Preferences - Customize certain features of EasyAuth to suit your preferred workflow.

2.4.1 Tools menu

- Reorder accounts - Drag and drop items in your list of accounts to customize the order in which they are displayed.

- Sort accounts - Organize the list of accounts by a predefined ordering: alphabetical, recently used, or usage count.

2.4.2 Help Menu

- Quick Start - a brief one-page summary of the essential steps of using EasyAuth.
- User Manual - a link to this user manual
- About - a dialog displaying the version number and build date and a link to the repository on Github.





## 3.1 Adding a New Account

An "account" is the information used to authenticate you with an online service (i.e., website).
An account is comprised of three items:
1. A secret key provided during the setup process on the website. 
2. The name of the online service that is authenticated with ("the provider")
3. A label to aid in remembering which login this account is associated with.  Usually the label is the username or 
email address that you login with.  

A new account is created on the Add Account dialog page.

### Step-by-Step Instructions

1. In the main window, click on the "Add Account" button (or use the keyboard shortcut, Alt+A).  There is also an "Add Account" option under the File menu.
2. The Add Account Dialog will appear.
 <insert image>
3. The easiest way to proceed is to have the application fill in the fields automatically from a QR code.
Open your web browser to the website 2FA setup page that presents a QR code.
In EasyAuth, click the "Scan QR code" button.
If the QR code is visible on the screen EasyAuth will find it and fill in the form fields.  
A brief notification popup will be displayed with the message "QR code found!"
<insert image>
4. In the rare situation that you don't have a QR code the form fields can be filled manually.
     - **Provider**: Enter the name of the website or online service provider (e.g., Google, GitHub).
     - **User**: Enter a label for the account. This is usually your username or email associated with the account. 
   If you have multiple logins on the same website this field distinguishes between them.
     - **Secret Key**: Enter the secret key provided by the service provider. 
This key is used to generate the passcodes you will use to authenticate with the website. 
Notice that the Save button is disabled until all three fields are completed.
5. Another option is to scan the QR code from an image in a file that you have obtained from some external source.
This is achieved by clicking the radio button for "File" and then clicking "Scan QR code". 
A file chooser dialog will appear from which you can select the image file.
6. Click the Add button. The account will be created and the dialog will close. 
In the main window the new account information is displayed at the top of the list. 
The provider and user fields are shown on the left and on the right is the TOTP code. 
<insert image>

### Tips

- **Copy and Paste**: If for some reason the QR code doesn't scan correctly you can copy the secret key from the service provider and paste it into the Secret Key field.

## 3.2 Verification with the TOTP code
During the login process a website will prompt you for a verification code. 
EasyAuth generates a verification code for you automatically so all you have to do is paste it into the website form. 
### Step-by-Step Instructions
1. On the main window locate the account for the website requesting verification.
(The search field can be used for finding a desired account.)
2. Click the 6-digit TOTP code to copy it to the clipboard. 
A brief popup will announce "Copied" to acknowledge the operation.
3. Return to the website verification form and paste the six-digit code into the verification field.
That's all there is to it. 
4. If you are delayed in completing the copy-and-paste operation the 30-second activation period may expire and the website will decline to verify you.
Simply click the next TOTP code that appears in the main window and try again.

## 4.1 Editing an Existing Account

Editing an existing account in EasyAuth allows you to update the details of an account, such as the provider, user, and secret key. 
In most cases this option is not needed as the information obtained from the QR code during account creation is the most accurate and reliable. 
However, should you desire to customize the account info, this dialog provides the mechanism for updating account info.

### Step-by-Step Instructions

1. **Open the Edit Account Dialog**:
   - In the main window, locate the account you want to edit.
   - Click the pencil icon <image here> next to the account. The Edit Account Dialog will appear.

2. **Update Account Details**:
   - The Edit Account Dialog will display the current details of the account.
   - Update the following fields as needed:

     - **Provider**: Enter the new name of the website or service provider.  
     - **Label**: Enter the new label for the account. This is usually your username or email address associated with the account.
     - **Secret Key**: Enter the secret key provided by the website.
   - The "Lookup" button displays a dialog that lists known providers of two-factor authentication.  Selecting an item from this list assures that the spelling of the provider name is correct and the corresponding favorite icon will be displayed. 

3. **Save Changes**:

   - Once you have updated the necessary details, click the "Save" button.
   - The changes will be saved, and the dialog will close.

   - After saving, the updated account will appear in the list of accounts in the main window.

4. **Account Details**: 

   The lower portion of the Edit Account dialog displays details about the account.

   - Last Used: The date the last time you used a TOTP for the account.
   - Usage Count: The number of times you used a TOTP for the account.
   - Reveal QR code:  This button displays the QR code for the information in the account.  This QR code can be scanned for importing the account into another application.

## 4.2 Deleting an Account

Deleting an account in EasyAuth removes the account from your vault. 
This action is not reversible should be used with caution.  When you delete the account you lose the secret key from which TOTP codes are generated and you lose the ability to authenticate with the website.  **You will no longer be able to login to the site**.  The only way to regain access to the website will be to use a recover code that was provided when you enabled two-factor authentication.  EasyAuth does not store recover codes.  It's your responsibility to save recover codes in a secure location. 

### Step-by-Step Instructions

1. **Open the Edit Account Dialog**:
   - In the main window, locate the account you want to delete.
   - Click the "Edit" button next to the account. This will open the Edit Account Dialog.
2. **Delete the Account**:
   - In the Edit Account Dialog, click the "Delete" button.
   - A confirmation dialog will appear, asking you to confirm the deletion.
3. **Confirm Deletion**:
   - If you are sure you want to delete the account, click "Yes" in the confirmation dialog.
   - The account will be deleted, and the dialog will close.
   
   - After deleting, the account no longer appears in the list of accounts in the main window.

### Tips

- **Backup**: Before deleting an account, consider making a backup of the account details by using the Export feature or by saving the QR code.
- **Confirmation**: Always double-check the account details before confirming the deletion to avoid accidental removal of the wrong account.
