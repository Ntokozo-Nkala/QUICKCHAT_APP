=====================================================================
QuickChat App 
=====================================================================
QuickChat is a Java console chat application for registering a local user, logging in, and creating, sending, 
storing, searching, and reporting text messages. It uses a menu-driven terminal interface, Maven, and JUnit 5.

The application has no network or database dependency. Account and message state is held in memory while the program is running.

<> Features:
** Account Registration **
Collects a user's first name, surname, username, password, and cellphone number.
Requires usernames to contain an underscore and be no more than five characters.
Requires passwords to contain:
At least eight characters
One uppercase letter
One number
One supported special character
Requires an international code and 8-12 digits of a cellphone number.
Stores one successfully registered account for login.


** Login **
Accepts a username and password.
Verifies credentials against the registered account.
Uses the logged-in user's cellphone number as the message sender number.
Requires registration before login.


** Messaging **
Prompts user for a recipient cellphone number and message.
Repeatedly prompts until the recipient number is valid.
Limits messages to 250 characters.
Generates a 10-digit message ID.
Creates a message hash in this format:
Text
<first 2 characters of ID>:<message number>:<FIRSTLETTERS><LASTLETTERS>
Supports sending, disregarding, deleting, and storing messages.

** Stored-Message Tools **
The stored-message menu can:

Display senders and recipients
Find the longest stored message
Search messages by message ID
Search messages by recipient
Delete messages by hash
Generate a text report containing sender, recipient, ID, hash, and message content
