## Enable SSH
By default on the Spreedbox SSH is disabled.  You can enable SSH by going to to the Admin Settings and under the Spreedbox section click the button 'Open Spreedbox setup'.
![](images/AdminMenu.png)

![](images/SpreedboxSettings.png)

Select the Services item from the menu on the left of the page.
![](images/SetupAdvanced.png)

The Services section contains a checkbox to enable or disable SSH.  Check the box to enable SSH so that you can connect to the Spreedbox via a terminal then click 'Save'.
![](images/SetupAdvanced-Services.png)

## Using SSH
If you are using a Windows PC then you will need to install SSH software so that you can connect to the Spreedbox via a command line.  You can download the putty client from http://www.putty.org/ 
After successful installation, run the PuTTY application and enter the Spreedbox IP Address into “Host Name (or IP address”.  Click [Open] to connect to Spreedbox.  A successful connection will open a black Terminal Window and show a warning about the certificate of the Spreedbox, you will need to accept the warning to continue connecting. You will be prompted in the terminal window for the user name and the password, enter spreedbox for both the username and password.

The default SSH username is spreedbox with password spreedbox.

**Important: Change your password!**
Change your common password right now. With SSH services enabled as above Spreedbox may be vulnerable by anyone having access to your local network.

To change your Spreedbox password use SSH Terminal, with the command:

$ sudo passwd spreedbox

Enter new UNIX password: myNewPassword9876

In the example above the password is changed to 'myNewPassword9876', you can choose your own combination of letters and numbers to use as your Spreedbox password.
