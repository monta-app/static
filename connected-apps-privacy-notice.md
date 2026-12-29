CONNECTED APPS PRIVACY NOTICE
=============================

Monta ApS  
Strandboulevarden 122, 2100 Copenhagen, Denmark  
Email: info@monta.com  
Company registration number: 41668385


## 1. About this notice

This notice supplements Monta's [Privacy Policy](https://monta.com/en/legal-risk-compliance/privacy-policy/). It covers the optional apps that a Monta customer can connect to their Monta account ("connected apps"). Each section below covers one connected app.

In this notice, "Monta", "we", "us" and "our" mean Monta ApS. "You" means the Monta customer, and the person who connects an app for the customer.

Connecting an app is optional. You can disconnect it at any time.

Monta is the data controller for the personal data described in this notice. Where this notice says nothing, the Privacy Policy applies.

## 2. Google Calendar and Google Meet

When you connect a Google account to Monta, Monta's products can put the work you schedule in Monta into Google Calendar, as events in calendars that Monta creates in that account, and can add a Google Meet link to those events. You connect and disconnect a Google account in Monta Hub.

### 2.1 What Monta asks Google for

When you connect a Google account, Monta asks Google for these permissions:

- `https://www.googleapis.com/auth/calendar.app.created`: to create secondary calendars in the account, and to create, change and delete events in those calendars.
- `openid` and `https://www.googleapis.com/auth/userinfo.email`: to identify the connected account by its email address.

Monta can't see the account's other calendars, or the events in them.

### 2.2 What Monta receives from Google and keeps

- The email address of the connected Google account.
- The permissions you granted.
- The OAuth tokens Google issues, which let Monta manage the calendars it created.
- The IDs of the calendars Monta created.
- For each event Monta creates: its ID, its link in Google Calendar, and its Google Meet link and meeting code.

To keep its events up to date, Monta reads only the calendars it created and the events in them.

### 2.3 What Monta sends to Google

Monta sends your own data to Google, on your instruction. For each event, Monta sends the information the event needs, such as:

- a title and a description of the scheduled work, which can include links to it in Monta;
- the start and end time;
- the address where the work takes place;
- the email addresses of the guests that you, or your settings, invite;
- a request for a Google Meet link.

Monta doesn't put passwords or payment details in events. If your settings send invitations, Google, not Monta, emails them to the guests.

Google processes this information under your own agreement with Google, and may do so outside the EU/EEA.

### 2.4 How Monta uses this information

Monta uses this information only to:

- create, update and cancel events, with their Google Meet links, in the calendars Monta created;
- show in Monta's products which Google account is connected and its status, and the events and Google Meet links Monta created, to you and to the people the events are for.

### 2.5 Legal basis

Where you are the customer, Monta processes this information to perform its contract with you (Art. 6(1)(b) GDPR). For other people, such as the person who connects the account and the guests, Monta relies on its and the customer's legitimate interest in scheduling and coordinating the work (Art. 6(1)(f) GDPR), as for contact persons in section 2.3 of the Privacy Policy.

### 2.6 How Monta stores and protects this information

Monta stores this information in its databases on Amazon Web Services (AWS), in the EU (Ireland).

Monta encrypts the OAuth tokens with AWS Key Management Service (KMS) envelope encryption. Only the Monta service that calls Google can decrypt them. Monta's products never show them.

### 2.7 Disconnecting, and what Monta keeps

You can disconnect a Google account in Monta Hub at any time. When you do, Monta:

- revokes its access at Google;
- deletes the OAuth tokens;
- stops writing to the calendars it created.

If Google can't revoke the access at that moment, the account stays connected and Monta Hub tells you, so you can try again.

Where Monta offers it, you can choose to first remove upcoming events from the calendar. Past events always stay. The calendars Monta created, and any events left in them, stay in your Google account. You can delete them in Google Calendar.

After you disconnect, Monta keeps a record that the account was connected: its email address, and the IDs and names of the calendars Monta created. Monta also keeps each event's ID, link and Google Meet link with the work it was created for. Monta stores this information as described in section 5 of the Privacy Policy.

You can also remove Monta's access in your Google account, at [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions). Monta can then no longer use the account. The next time Monta tries, Monta Hub marks the account as needing to be reconnected. To also delete the tokens Monta holds, disconnect the account in Monta Hub.

### 2.8 Sharing and limited use

Monta does not sell this information. Monta does not share it with third parties, except the service providers Monta needs to provide this integration, such as AWS for hosting, or where the law requires it.

Monta does not use this information for advertising. Monta does not use it to develop, improve or train generalised artificial intelligence or machine learning models.

Monta's employees do not read this information, except where needed for security purposes, to comply with applicable law, or with your consent to help you with a support request.

Monta's use and transfer of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 3. Questions

If you have any questions about this notice, or you wish to exercise your rights as described in the Privacy Policy, you can contact Monta at info@monta.com.

## 4. Amendments to this notice

Monta may update this notice, for example when we add a connected app. Below is the date of the most recent version.

Date of the most recent version of this notice: 16 December 2026.
