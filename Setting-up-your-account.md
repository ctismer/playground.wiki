# Getting Started as an eHealth devops newbie.

## Setting up your account.

If you are working at eHealth, you need several tools.

- a password manager:
  As an devops member, you have access to a lot of secrets via your
  personal passwords. We do not enforce immediately, but strongly recommend
  to switch to using a password manager ASAP.

- Communication is largely done via slack (XXX add more info, URL, app)

  - when logged into slack, you should navigate to the most often used channels
    and make them `starred`by clicking the star in the top left corner of the channel's
    window.

- your get your own gmail account at ehealth. Example:
  My email address is `christian.tismer@ehealthafrica.org`, which is a custom
  email service from gmail.

  Note: You need to be aware of your email identity in the google browser. You can have
  multiple identities and need to switch to the right one, often.

- you will become subscribed to very many github repositories. Be prepared to set up filters
  for those which are most relevant for you. The problem is that you are usually still the
  same personality on github, that now receives notifications from a lot of new subsribed
  repositories.

  It seems to be a valid alternative to create a new github user just for ehealth
  and keep the gmail and github accounts separate. XXX will try that at some point.

- The [**directory of documentation**]
  (https://drive.google.com/drive/u/1/folders/0B40AhgsIbVk2fklYeEFjLWNSekpXTUpZS2E3WExEMXZDOE5NZk8xYWoyU2RJRDFURlNDalk):

  You should add that folder to [**My Drive**](https://drive.google.com/drive/u/1/my-drive)
  for easy access.
  The folder is only reachable from your eHealth google account `<username>@ehealthnigeria.org`.

- you need to access the [**eHealth shared credentials**]
  (https://docs.google.com/spreadsheets/d/1p7n7yaBO8LEsabhUxuDISfmfXSk2PdHQcMqQYJpdmac/edit#gid=1790878874)
  file quite often. The file lives in google docs and is only accessible if you are logged
  into your `<username>@ehealthnigeria.org` account. This file contains a lot of restricted
  info. It makes sense to put that into [**My Drive**](https://drive.google.com/drive/u/1/my-drive)
  as well or even pin it to the bookmarks bar of your browser.

### Some unsorted notes:

- pull requests are not so obvious to find. They are easily visible in the github web ui.

- the repository
  `https://github.com/eHealthAfrica/ehealth-deployment` is divided into multiple branches.
  These branches are needed in parallel, so it is highly recommended to check them out
  individually. The important branches are found in the README.md file of branch `ansible`
  (the default branch on github).
