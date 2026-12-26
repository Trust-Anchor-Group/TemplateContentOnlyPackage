Title: Neuro-Access
Description: This page displays the contents of the Neuro-Access ID used to login.
Date: 2024-08-01
Author: Peter Waher
Master: Master.md
UserVariable: QuickLoginUser
Login: Login.md

=============================================

Neuro-Access
---------------

This page can be viewed by users who authenticate themselves using Neuro-Access (or similar digital identity).
Below, you will find what information is found in the ID you used to login to the service.

| General Information                                                          ||
|:----------------|:------------------------------------------------------------|
| Id              | <code>{{MarkdownEncode(QuickLoginUser.Id)}}</code>          |
| Provider        | <code>{{MarkdownEncode(QuickLoginUser.Provider)}}</code>    |
| State           | `{{QuickLoginUser.State}}`                                  |
| User Name       | <code>{{MarkdownEncode(QuickLoginUser.UserName)}}</code>    |
| Full Address    | <code>{{MarkdownEncode(QuickLoginUser.FullAddress)}}</code> |
| Network Address | <code>{{MarkdownEncode(QuickLoginUser.Jid)}}</code>         |
| Created         | `{{QuickLoginUser.Created}}`                                |
| Updated         | `{{QuickLoginUser.Updated}}`                                |
| From            | `{{QuickLoginUser.From}}`                                   |
| To              | `{{QuickLoginUser.To}}`                                     |

| Encoded Properties                             ||
|:-------------------------|:---------------------|
{{foreach Property in QuickLoginUser.Properties do
	]]| <code>((MarkdownEncode(Property.Key) ))</code> | <code>((MarkdownEncode(Property.Value) ))</code> |
[[}}

| Cryptographic Information                                                           ||
|:---------------------|:--------------------------------------------------------------|
| Client Key Algorithm | <code>{{MarkdownEncode(QuickLoginUser.ClientKeyName)}}</code> |
| Client Public Key    | `{{QuickLoginUser.ClientPubKey}}`                             |
| Server Signature     | `{{QuickLoginUser.ServerSignature}}`                          |

{{
AttachmentIndex:=0;
foreach Attachment in QuickLoginUser.Attachments do
(
	]]

| Attachment ((++AttachmentIndex))                                       ||
|:-------------|:---------------------------------------------------------|
| Id           | <code>((MarkdownEncode(Attachment.Id) ))</code>          |
| Content-Type | <code>((MarkdownEncode(Attachment.ContentType) ))</code> |
| File Name    | <code>((MarkdownEncode(Attachment.FileName) ))</code>    |
| Signature    | `((Attachment.Signature))`                               |
| Timestamp    | `((Attachment.Timestamp))`                               |
| URL          | <code>((MarkdownEncode(Attachment.Url) ))</code>         |
[[;

	if StartsWith(Attachment.ContentType,"image/") then
		]]|>> <img src="((HtmlAttributeEncode(Attachment.BackEndUrl) ))" class="ImageAttachment"/> <<||
[[
)
}}



