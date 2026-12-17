# Keeping the Church Website Going

REFERENCE — written for whoever looks after the site next. Keep it
current when an account, owner or step below changes.

Right now Kevin looks after the site and Danny is the temporary backup
(Dec 2026). Long term this belongs with a church administrator, if the
church gets one.

## The short version

The website **keeps running by itself.** Nobody has to do anything for
it to stay online. Two things keep it alive:

1. **The domain renewal** (the name DoubleBranchBaptist.org). It costs
   about $12 a year and renews automatically on the church card. If that
   card is replaced or expires, update it at the registrar. **If the
   renewal fails, the site's address stops working.**
2. **The GitHub account** that holds the site. Hosting is free. It only
   needs at least one person who can still log in.

Everything else is keeping the information up to date.

## Where things live

| What | Where | Who can get in |
|---|---|---|
| Church email | doublebranchbaptist@gmail.com | Church leaders hold the login |
| Website files and hosting | GitHub organization DoubleBranchBaptistChurch, project `DoubleBranchWebsite` | Kevin (owner), church account (owner); Danny to be added |
| Domain name | Registrar account under the church email (once bought) | Whoever holds the church email |
| Events | Google Calendar on the church email | Whoever holds the church email |
| Sermons and live stream | YouTube, @DoubleBranchBaptist, on the church email | Whoever holds the church email |

Passwords are **never** written in this file or anywhere in the project.
The project is public. Keep them with the church leaders.

## Most common updates

- **An event:** add it in Google Calendar on the church email, on the
  right ministry calendar. The Events page picks it up within minutes.
  No website editing is needed.
- **A service time, address or ministry:** a one-line change on GitHub.
  See the table in `docs/README.md`, or the step-by-step guide "How to
  Edit the Double Branch Website" (Kevin can share it).
- **Anything bigger** (a new page, new photos, rewording): easiest with
  Claude. Go to claude.ai/code, open the DoubleBranch project, and say
  what you want in plain words. Claude knows the project's rules: it
  checks facts and keeps photos of children off the site.

## What never goes on the site

Members' phone numbers, emails or home addresses; prayer requests;
anyone's health or family news; giving records; photos where a child
can be recognized. Adults appear in photos only with their OK. New
wording on the public site gets leadership's OK first (Kevin signs off
for leadership today).

## If something looks broken

- **The site didn't update after a change:** usually a spacing mistake
  in a `_data` file. The old version stays up, and GitHub emails the
  account owner. Undo the last change and save again, or ask Claude to
  fix it.
- **The address doesn't load at all:** check the domain renewal first.
- **Events disappeared:** the calendar may have been set to private. In
  Google Calendar, make it public again.

## Handing it on

When the person looking after the site changes:

1. Add the new person as an owner on GitHub before the old one leaves.
2. Make sure they can get into the church email.
3. Update the names at the top of this file.
