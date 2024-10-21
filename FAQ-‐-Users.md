## How to report an incorrectly classified mail (False-Positive or False-Negative)

MailCleaner was designed as a community and collaborative anti-spam software. To be more precise, the MailCleaner core team maintains many databases in real-time to improve the spam detection based on reports for all of our users.

When a user reports a mis-classified email to us we will train those databases, add entries to our reputation databases and possibly create SpamC (SpamAssassin rules) to address targeted issues so that you and all other users can benefit from those reports.

For each of the following reports, when we ask you to send it to a specific email address, we are expecting that you use your mail reader to forward a copy of the email as an attachment to that address. This can be done in the following mail readers by:

* Outlook 2013-2016 - On the spam message, near the "Forward" Button, click on "More ▼", then click on "Forward as attachment".
* Outlook 2007-2010 - Click on the spam message, then in Home tab, click on the more button (subcategory Respond), then click on "Forward as attachment".
* Thunderbird - Right click on the spam message, "Forward and Redirect", "As Attachment"
* Others - Try to find the "Forward as attachment" button, usually near the "Forward" button or by right clicking the message.

### False-Positives

If you get messages that you think should not have been stopped by MailCleaner but they were, please report those to nospam@mailcleaner.net

### False-Negatives Spams

If you get messages that you think should have been stopped by MailCleaner but they were not, please report those to spam@mailcleaner.net

### False-Negative Newsletters

If you get messages that you think should have been classified as newsletter but they were not, please report those to newsletter@mailcleaner.net

### False-Negative Phishing E-mails

If you get messages that you think should have been classified as phishing but they were not, please report those to phishing@mailcleaner.net

### False-Negative Viruses

If you get messages that you think should have been detected as virus but they were not, please report those to virus@mailcleaner.net

### Notes

You will not get a dedicated response to these reports, or necessarily see immediate effectiveness from the analysis that was done. Our Bayesian analysis system is a form of machine learning which can require several instances of similar messages to reinforce the training enough to have a consistent impact.

Community Edition users will only download the latest Bayes data once per month. Enterprise Edition will download it up to every 15 minutes (typically a few times per day).

Email reported to spam@mailcleaner.net are processed daily by a human-assisted parser. One of the features is to detect the URLs used in the message to blacklist them. If these staff reviewers notice regular, or particularly egregious patterns in the mails, they may opt to make a more general adjustment via SpamAssassin rules which are made available to Enterprise Edition users only.

Email reported to virus@mailcleaner.net are shared daily with our anti-virus partners so that they can generate new virus signatures.

## Why do some of my emails arrive with `{?Spam}` in the subject (or similar)

The MailCleaner user experience operates in 2 main ways depending on your user preference setting. If you have access to log in to MailCleaner you will find this preference from [`Configuration->Address settings->For each message detected as spam`](https://github.com/MailCleaner/MailCleaner/wiki/User-Interface#Address-settings):

* retain in quarantine (AKA Quarantine Mode)
* deliver with subject keyword (AKA Tag Mode)

If you see a pattern like `{?Spam}` in the subject, it is probably because you are running in Tag Mode. This tag is added so that you can still receive the message, instead of having to recover it from the [`Quarantine`](https://github.com/MailCleaner/MailCleaner/wiki/User-Interface#Quarantine) or via a daily summary report, but you will be able to still treat it with caution.

In most cases, you administrator can configure your mail server to automatically send messages with this tag into your Junk folder instead of your Inbox. If they have not done so, you can probably set up a filter in your mail reading application to do this instead.

So, this tag indicates that we think the message is spam and you can make any of the normal adjustments if you think this is incorrect (eg. report false-positives, whitelist, etc.). Note that it may have actually been detected as a newsletter and you may be configured to treat newsletters as if they are spam (`For each message detected as newsletter` setting further on the same `Address Settings` page). If you don't consider newsletters to be spam, you can set them to be `deliver`ed, instead.

Note that this tag can modified, so it may not be exactly `{?Spam}`.

## Why do some of my emails arrive with `{?Content}` or `{?Virus} in the subject

This tag will appear when an attachment has been stripped out of the email because it was detected to contain a virus or some other form of content that your administrator does not allow (eg. attachment types, specific HTML elements, etc.). You should find that it will contain a new attachment like `AttentionVirus.txt` which provides details on how to recover that attachment if you think it was a false-positive. You can also see the next section for more details.
 
## How do I release an item blocked in the Content Quarantine

Only an administrator can release items from the Content Quarantine.

When an attachment is stripped, the email will contain an attachment like `AttentionVirus.txt`. This will contain details of the stripped attachment including an ID like:

    host1:20240101/1abcde-00000000000-1234

You can provide this ID to one of your system administrators. If you don't know who this is, check the Headers of any incoming email and look for the email address in the `X-MailCleaner-Information` header.

If you are using the MailCleaner Cloud Service, please use this form to request that the item be released:

    http://www.mailcleaner.net/support/dangerous-content-release.html

## Password protected archive has been blocked

Password protected archives are a very well known way of distributing viruses, since the scanner cannot access the virus in order to identify it.

MailCleaner has a default policy to block password-protected archive files. Content protection features will override regular whitelists, but your admin can potentially make exceptions to this policy [as discussed here](https://github.com/MailCleaner/MailCleaner/wiki/FAQ-%E2%80%90-Administrators#whitelisting-a-domain-for-password-protected-archive-detection).

Without a whitelist, you can propose that the sender does one of the following:

* encrypt mail with  PGP / smime, which will not be blocked by MailCleaner by default
* drop the secure content on an online storage with restricted access, and provide a private link
* send the secure content through another private domain not filtered by MailCleaner

### Are password-protected ZIP files secure?

Extract of this conversation for extra information about security and password protected archive.

source: http://security.stackexchange.com/questions/35818/are-password-protected-zip-files-secure

> Following my answer. If I can list contents of password-protected ZIP file, check the file types of each stored file and even replace it with another one, without actually knowing the password, then does the ZIP files can be still treated as secure?
> 
> This is completely insecure in terms of social engineering / influence etc.
> 
> I can hijack (intercept) someone else's file (password-protected ZIP file) and I can replace one of files it contains, with my one (fake, virus) without knowing the password. Replaced file will remain unencrypted, not password-protected inside ZIP, but other files won't be modified.
> 
> If victim unpack a password-protected archive, extracting program will ask for the password only once, not every time per each file. So, end user will not see difference -- whether program does not ask for a password, because it already knows it (original file) or because that one doesn't need a password (file modified by me). This way, I can inject something really bad into password-protected ZIP file, without knowing its password and still count on, that receiver will be fouled and assume, file is unmodified.
> 
> Am I missing something or this is really wrong? How can we say about something in terms of security, if password is not required to introduce any modifications in password-protected file?