Title: Neuro-Access Logout
Description: This page logs you out from Neuro-Access on this site.
Date: 2024-08-01
Author: Peter Waher
Master: Master.md

=====================================================================================

Neuro-Access Logout
======================

{{
/* Pages, and texts in them, can make the browser load this page. This must not log out the user. */

Destination:=Request.Header["Sec-Fetch-Dest"];
Site:=Request.Header["Sec-Fetch-Site"];

if !exists(QuickLoginUser) then
	]]You're not logged into the system.[[
else if (empty(Destination) or Destination="document") and (empty(Site) or Site="same-origin" or Site="none") then
(
	/* If the identity belongs to a user of the administration, the same login was used to log in that user also. */
	if !empty(User.LegalId ??? "") and User.LegalId=(QuickLoginUser.LegalId.Id ??? "") then Destroy(User);

	Destroy(QuickLoginUser);
	]]You have successfully logged out of the system.[[
)
else
	]][Click here to log out of the system.](/TemplateContent/LogOut.md)[[
}}

[Click here to go back to the main page.](Index.md)

