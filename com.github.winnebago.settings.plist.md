# com.github.winnebago.settings.plist

This plist contains the order in which the scripts are run and also contains items that should be configured for your deployment.

### companyName Key
Enter the company name that was entered in .winnebago.conf

### vpnToolPath Key
If your organization has a VPN tool to allow external users to reach your network, enter this here.  If the Winnebago cannot reach your DC, the user will be presented with a dialog to either try again or to connect to VPN.

### vpnBundleID Key
The bundle ID of your organization's VPN client.

### processCompleteText, networkCheckText, revertText, failureText Keys
This information will display to the end user when running the Winnebago tool.  Configure these to your needs. 