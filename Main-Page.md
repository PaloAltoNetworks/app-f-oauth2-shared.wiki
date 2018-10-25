# Main Application Page

![Overview Image](https://github.com/PaloAltoNetworks/app-f-oauth2-shared/blob/master/wiki/mainpage_01.png)

This minimalist reactive application is structured in two sections:
* Application Framework provided fields / operation controls
* Long Term Token controls

If needed, the user can delete the Logging Service instance. To do so, though, he will be requested first to delete or revoke any remaining long term token already issued.

The user can use the lower panel to issue new long term tokens bound to that Logging Service instance. Once issued, they can be revealed (for copy/paste operations), revoked and deleted. Visual indication is provided for already revoked or expired long term tokens.