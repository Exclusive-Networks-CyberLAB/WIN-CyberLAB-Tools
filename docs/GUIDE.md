# CyberLAB Toolbox: the guide

How to use every part of the toolbox, one menu at a time. The short version is in the [README](../README.md).

- [Start it](#start-it)
- [Find your way around](#find-your-way-around)
- [I want to...](#i-want-to)
- The menus: [Domain](#domain) | [System overview](#system-overview) | [Expand C: drive](#expand-c-drive) |
  [Virtual USB drive](#virtual-usb-drive) | [Computer name](#computer-name) |
  [Accounts and sign-in](#accounts-and-sign-in) | [Country and time zone](#country-and-time-zone) |
  [Network and firewall](#network-and-firewall) | [Toolbox](#toolbox) | [Shared folders](#shared-folders) |
  [Security and demo set-up](#security-and-demo-set-up)
- [Changing your mind: put things back](#changing-your-mind-put-things-back)
- [Start one job without the menu](#start-one-job-without-the-menu)
- [If something goes wrong](#if-something-goes-wrong)

## Start it

The toolbox is made for lab VMs with Windows Server 2022 or 2025. You need administrator rights.

**The quick way.** On the VM, right-click **Start**, choose **Terminal (Admin)** or **Windows PowerShell (Admin)**, and
paste this line. It downloads the newest version from GitHub, starts it and leaves nothing installed:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; 'CyberLAB Toolbox is starting, please wait...'; & { $ProgressPreference='SilentlyContinue'; iwr https://raw.githubusercontent.com/Exclusive-Networks-CyberLAB/WIN-CyberLAB-Tools/refs/heads/main/CyberLAB-quickstart.ps1 -UseBasicParsing } | iex
```

**From a downloaded copy.** Download `CyberLAB-quickstart.ps1`, open PowerShell in that folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\CyberLAB-quickstart.ps1
```

**Keep it on the VM.** In the toolbox choose **Toolbox > Install the 'cyberlab' command and desktop shortcut**. That saves a
copy on the VM, also when you started the quick way. From then on, open a new PowerShell window and type this, even without
internet:

```powershell
cyberlab
```

## Find your way around

![The main menu](images/main-menu.png)

The left side is the menu. The right side explains the highlighted line. You can look around safely: the toolbox asks before
it changes a setting. Only these happen without a yes/no question:

- installing the `cyberlab` command
- creating, plugging in or unplugging the virtual USB drive
- opening AD Lab-prep
- the first time you start the toolbox in Windows Terminal: Terminal gets the Consolas font (**Toolbox > Windows Terminal
  font** puts the old one back)

| Key | What it does |
| --- | --- |
| Up / Down | Move the highlight or scroll the page (Page Up, Page Down, Home and End work too) |
| Enter or Right | Choose the highlighted line |
| 1 to 9, letters | Choose a line straight away |
| Esc or Left | Go back. Esc also cancels a question |
| Y / N | Answer a yes/no question. "Y" is enough, no Enter needed |
| F1 | Help for the page you are on |
| Q | Leave the toolbox (in the main menu) |

The bottom line shows the keys of the page you are on. If there is no room for all of them, **F1** shows the full list. A
dimmed line in a menu cannot be used at the moment: highlight it and the right side says why. Lines marked "(opt-in)" stay off
until you switch them on yourself.

In a question, Left and Right only move between the answers. In a box for typing they move the cursor.

Reports use the same marks everywhere:

| Mark | Meaning |
| --- | --- |
| `[ OK ]`, `PASS` | Fine |
| `[INFO]`, `INFO` | Good to know |
| `[SOON]`, `[WARN]`, `WARN`, `[MISS]` | Have a look |
| `[FAIL]`, `FAIL` | This does not work |
| `SKIP` | Not needed here, or not checked. The line says why |
| `[ ?? ]`, `??` | Not known, usually because it could not be read or checked |

**Lists you can search.** Long lists (countries, people, groups) have a **Find** line at the top. Just type: a few
letters are enough. To find people in a domain, type the start of a first name, last name or account name and press
**Enter**. **F4** starts a new search. In lists with `[ ]` boxes you tick lines with **Space** or **Right** and finish with
**Enter**.

You can make the window bigger or smaller at any time. Do you prefer simple numbered lists, or do the frames look wrong?
Install the `cyberlab` command ([Start it](#start-it)), then type `cyberlab -Classic` for simple lists or `cyberlab -Ascii`
for plain frames.

## I want to...

| I want to... | Go to |
| --- | --- |
| build a lab domain | [Domain > Build a new domain](#build-a-new-domain) |
| put a server into a domain | [Domain > Join this computer to a domain](#join-a-domain) |
| fill a lab domain with users and groups | [Domain > AD Lab-prep](#ad-lab-prep) |
| give everybody a shared drive | [Shared folders > S: drive for everyone](#s-drive-for-everyone) |
| share a folder with one team | [Shared folders > Folder for certain people](#folder-for-certain-people) |
| find out why somebody cannot sign in | [Accounts and sign-in > Sign-in check](#sign-in-check) |
| get RDP to work, for example the RDP button in CloudShare | [Accounts and sign-in > Force Remote Desktop on](#force-remote-desktop-on) |
| open a port in CloudShare without shutting all the others | [CloudShare: the list of allowed ports](#cloudshare-the-list-of-allowed-ports) |
| let everybody use Remote Desktop | [Accounts and sign-in > Remote Desktop access](#remote-desktop-access) |
| see which passwords run out soon | [Accounts and sign-in > What's about to run out](#whats-about-to-run-out) |
| use the space after making the disk bigger | [Expand C: drive](#expand-c-drive) |
| pretend to plug in a USB stick | [Virtual USB drive](#virtual-usb-drive) |
| get my time zone, dates and keyboard | [Country and time zone](#country-and-time-zone) |
| connect a firewall, VPN or MFA appliance to Active Directory | [Security and demo set-up > Appliance sign-in](#appliance-sign-in-ldap-and-ldaps) |
| know whether an EDR agent can reach its cloud | [Security and demo set-up > Security agent readiness](#security-agent-readiness) |
| have good logs for a SIEM demo | [Security and demo set-up > Security logging for SIEM](#security-logging-for-siem) |
| see whether Windows recorded what I just did | [Security and demo set-up > Event watch](#event-watch) |
| see what could interrupt my demo in the next two hours | [Security and demo set-up > Last check before the demo](#last-check-before-the-demo) |
| have files with personal data for a DLP demo | [Shared folders > Sample files for demos](#sample-files-for-demos) |
| see who opened or deleted a file | [Shared folders > Log who opens files](#log-who-opens-files) |
| send the CyberLAB team what they need to help me | [Toolbox > Make a support bundle](#make-a-support-bundle) |
| know what the toolbox left switched on before I save a template | [Toolbox > Still switched on](#still-switched-on) |

## Domain

### Build a new domain

Turns this server into the first domain controller of a new domain, with DNS.

Before you start: do you want another name for this server? [Change it first](#computer-name) and restart. The toolbox cannot
undo a built domain, so take a CloudShare snapshot if you may want to go back.

1. Choose **Domain > Build a new domain**.
2. Type the domain name, for example `lab.local`, and check the short (NetBIOS) name, here `LAB`.
3. Type a password for the "restore mode" (DSRM) twice. Use a strong one and keep it somewhere safe: you need it only to
   repair Active Directory one day.
4. Read the summary and press **Y**. It takes about 5 to 15 minutes, and you do not have to stay.

![The summary before the domain is built](images/domain-build.png)

When it is done, the toolbox shows what to do in CloudShare and asks whether to restart:

![The restart question with the CloudShare steps](images/domain-restart.png)

Press **Y**, then set the domain for this VM in CloudShare while it restarts, and refresh the CloudShare environment
viewer when the VM is back. That way CloudShare signs in with the domain account straight away.

Not ready yet? Choose **Not now**. When you are, press **R** in the main menu: the steps are shown again.

### Join a domain

1. Choose **Domain > Join this computer to a domain** and type the domain name.
2. Type the address of a domain controller. CloudShare shows the address of each VM. If one is filled in already, just
   check it.
3. Type a domain account that may join computers, for example `LAB\Administrator`.
4. Keep the computer name or type a new one, read the summary, and press **Y**.
5. Restart when the toolbox asks. It also shows what to set in CloudShare if you want CloudShare to sign in with the domain
   account.

![The summary before joining](images/domain-join.png)

You do not have to change the DNS settings yourself.

"Domain controller not found"? Check the address first. A domain controller that was just built or restarted needs a few
minutes before other computers can find it.

### Add an extra domain controller

**Domain > Add this server as an extra domain controller** works like a join, plus the "restore mode" password. You need an
account from Domain Admins. It does not ask for a new computer name, so [change the name first](#computer-name) if you want to.

Other computers may take up to a quarter of an hour to find a brand new domain controller. The health check shows whether they
can already, and offers to speed it up.

### Domain controller health check

Run it on a domain controller when something in the domain does not work. It shows what is fine and what is not, and offers
to fix what is easy to fix.

![The health check of a domain controller](images/domain-health.png)

### AD Lab-prep

Fills a lab domain with users, groups and computers.

**Use it only in a lab.** It changes the domain, and the toolbox cannot undo that. Take a CloudShare snapshot first if you may
want to go back.

![AD Lab-prep in the Domain menu](images/domain-menu.png)

1. On the domain controller, choose **Domain > AD Lab-prep**. It is downloaded and opens in a new window. The VM needs internet
   for this.
2. Windows asks for an account. Type a domain administrator, for example `LAB\Administrator`, and the password.
3. If the name of your domain does not look like a lab, you are asked to make sure. Type `YES` only if it really is a lab.
4. Type the number of a profile and press **Enter**. 1 is a well-protected domain. 2 to 4 are less and less safe on purpose, for
   security demos.
5. Wait for the summary, then close that window. The toolbox is still open behind it.

It also changes the password rules of the domain: after profile 1, new passwords need at least 16 characters.

What each profile does is on the [GitHub page of AD Lab-prep](https://github.com/Exclusive-Networks-CyberLAB/AD-Demolition).

## System overview

Everything about this VM on one page: Windows and its licence, memory, disks, network, whether the internet and the
domain controller answer, and a short "lab readiness" list. It changes nothing.

![System overview](images/overview.png)

**R** runs the checks again, **C** copies a summary you can paste into a ticket or a chat.

## Expand C: drive

Use this after you made the disk bigger in CloudShare. Windows does not take the new space by itself.

![Expand C: drive](images/expand-c.png)

- If the new space is directly behind C:, press **G** and then **Y**. It takes a few seconds.
- On many Windows Server VMs a small **recovery partition** is in the way, as in the picture. A deleted partition cannot be
  brought back, so take a CloudShare snapshot first if the VM matters to you. Then press **D** to delete it and grow C:. It
  asks first. Windows' recovery tools normally keep working. If they cannot, the toolbox says so and asks again.

## Virtual USB drive

Shows a drive that comes and goes like a USB stick.

![Virtual USB drive](images/usb.png)

- **Create new**: choose a size. The drive appears with its own letter.
- **Unplug** and **Plug in** as often as you like. The files on it stay.
- **Delete** removes the drive and everything on it. It asks first.

It is not a real USB device: security tools that block or log USB storage will not react to it.

## Computer name

Type a new name (up to 15 letters, digits and hyphens), confirm, and restart. In a domain, you also need an account that may
rename the computer.

Rename a server before you make it a domain controller. If you do it later, other computers may not find it for a while.

## Accounts and sign-in

### Change password

Changes the password of the account you are signed in with. **Change it in CloudShare too** (VM > Edit > credentials),
otherwise CloudShare's automatic sign-in stops working.

Is it a local account (one of this computer, not of a domain)? Then passwords saved in Windows or a browser on this VM, and
files this account encrypted, may no longer open afterwards. If you need them, change the password in Windows itself: send
**Ctrl+Alt+Delete** to the VM and choose **Change a password**. In a Remote Desktop window, press **Ctrl+Alt+End** for that.

Did you just build a domain? Restart first, then change the password.

### What's about to run out

One page for everything with an end date: your own password, the Windows licence, local accounts and domain accounts.

![What's about to run out](images/expiry.png)

- **D** opens the lists of the domain: passwords that expire within 14 days, expired ones, locked out, switched off, accounts
  that end within 14 days or have ended, and so on. You can search by name or look at one OU only.
- **F** finds one account and shows all its dates.
- **K** lets you type a domain account. You need it when you are signed in with an account of this computer only.
- **N** makes one account's password never expire. It asks first and can be put back with **P**.
- **W** activates Windows if it is not activated yet. It asks first.

### Sign-in check

"It says my password is wrong!" This page lists the failed sign-ins of the last 24 hours and says in plain words what
happened: a wrong password, a locked account, a switched-off account, a clock that is wrong, and more. Open it on the computer
where the sign-in failed. For a locked domain account, open it on the domain controller.

![Sign-in check](images/sign-in-check.png)

1. Press **F** and pick an account from the failed ones, or **S** to search for any account.
2. The next page shows the state of that account and what you can do: **unlock** it, **switch it on**, or remove "must
   change the password at the next sign-in".

![One account and its fixes](images/sign-in-account.png)

On a computer that has lost its link to the domain ("the trust relationship failed"), **L** repairs the link without
leaving and joining the domain again.

If the page says that something is "not recorded", it also says what to switch on, for example
[Security logging for SIEM](#security-logging-for-siem).

### Remote Desktop access

Shows whether Remote Desktop works here, who may use it, and who is signed in. Open it on the server that people connect to.
On a domain controller only administrators may use Remote Desktop, so there you can look, but not add people.

![Remote Desktop access](images/remote-desktop.png)

**A** adds people:

- **All users of LAB** (with your domain's short name instead of LAB): everybody, also accounts you make later.
- **Choose people or groups**: search by name, pick a group, or take everybody in an OU (up to 500 accounts).
- **Accounts of this computer**.

![Adding people to Remote Desktop](images/remote-desktop-add.png)

**K** checks one person and explains why they can or cannot connect. **S** signs out a session somebody left open. **X**
removes people, and **P** puts back an earlier change.

Does nobody get in at all? **F** opens the next page.

### Force Remote Desktop on

For "I click RDP and it does not connect", in CloudShare or in any other program. Open it on the VM you want to reach. In
CloudShare, use the VM's **console** for that: it works without RDP.

![Force Remote Desktop on](images/force-rdp.png)

The page checks everything this VM needs for Remote Desktop, and the account you are signed in with. The first line says whether
something stands in the way.

1. Press **F** and choose:
   - **Force everything**: repairs what is wrong and lets every program in, from every address. Take this one on a CloudShare VM.
   - **Only repair what is wrong**: everything else stays as it is.

   Is nothing wrong? Then F offers to force everything straight away.
2. Read the list of steps and press **Y**. It can take a minute. Anybody who is connected with Remote Desktop is cut off for a
   moment.
3. Press **W** and connect again. The page shows whether your connection arrives, and where it stops.

Does the page show **WHAT YOU HAVE TO DO**? Those are the things only you can change, for example the address of a network.

![What F is going to do](images/force-rdp-question.png)

**The page says that nothing is wrong, but RDP still does not open in CloudShare?** Press **F** and force everything, if you have
not done that yet: some programs cannot get in while NLA is on. Still nothing? The end of the page lists what to check in
CloudShare. Start with these three:

- **The list of allowed ports.** Is any port entered there, for example 445? Then only the ports in that list get in, and
  **3389** must be in it too. See [CloudShare: the list of allowed ports](#cloudshare-the-list-of-allowed-ports).
- **The password.** CloudShare signs in with the name and password that are stored there, and gives every new environment a new
  password. Press **T** to test your password, then type the same one in CloudShare under **Edit users & access**.
- **The address.** The addresses under **Edit Networks** must be the same as on the page, in the line "Network".

| Key | What it does |
| --- | --- |
| F | Forces Remote Desktop on, or only repairs what is wrong |
| W | Waits for a connection and shows how far it gets |
| T | Tests your password |
| N | Switches NLA off, or on again. With NLA, a program must send the name and password before Windows shows anything, and some programs cannot do that |
| S | Restarts the Remote Desktop service |
| U | Puts everything back that this page changed. The list in front of F says what cannot come back, for example a program it has to end |

With NLA off, everybody who can reach the VM sees its sign-in screen. So use a good password, and press **N** to switch NLA on
again when you do not need it off any more. **U** undoes everything this page did: if RDP did not work before, it does not work
afterwards.

## Country and time zone

Sets the time zone, the date and number formats, the location and, if you want, the keyboard of a country in one go.

1. Choose **Choose a country** and type part of its name or a city: `aus`, `Perth`, `Germany`. Highlight your country and
   press **Enter**.
2. Pick the city if the country has more than one time zone.
3. Check the summary. You can still change each line, test your keyboard (**K**) or correct the clock (**T**).
4. Press **A** to apply. Sign out and back in to see the new formats everywhere.

![The summary for a country](images/country.png)

**Copy to** in the summary says who else gets these settings. It starts on **New accounts**: people who sign in here for the
first time later. That needs a restart, and the toolbox asks for it at the end. You can add the sign-in screen, or choose
**Only this account** (no restart).

**Put back the previous settings** returns to what you had. **Keyboard check** has you type six characters and says whether
your keyboard and this VM agree. If they do not, a password you type can arrive wrong.

Only want another time zone? Choose **Time zone only**, then **S** to search by country, city or offset: `Germany`, `Manila`,
`UTC+10`.

## Network and firewall

**Network type and firewall** shows each network, whether Windows treats it as public, private or domain, what the firewall
lets in, and which programs listen.

![Network type and firewall](images/network.png)

- **Answer ping** lets other VMs in the same lab network ping this one. **Remove the ping rule** switches that off again.
- **Network scan** lists the devices that answer on this network. It needs [nmap](https://nmap.org/download); the toolbox
  tells you if it is missing.

### CloudShare: the list of allowed ports

CloudShare has a list of allowed ports for each network adapter of a VM. The toolbox cannot see it, and Windows does not show it
either. You find it in CloudShare under **Edit Networks** > the adapter > **Advanced Mode** > **More Details**, in the fields
**Allowed TCP Ports** and **Allowed UDP Ports**.

- **The list is empty:** it shuts nothing.
- **One port is in the list**, for example 445: from then on **only** the ports in the list get in. All others are shut, also RDP.

So before you add a port there, think of all the others this VM needs, and enter them together, with commas, for example
`445, 3389`. Then press **Save Changes**. The usual ones:

| Port | What for |
| --- | --- |
| 3389 | RDP (Remote Desktop) |
| 445 | Shared folders |
| 22 | SSH |
| 5901 | VNC on a Linux VM |
| 443, 80 | Web pages |
| 636, 389 | Sign-in of an appliance (LDAPS, LDAP) |

From the internet, a port also has to be one that CloudShare opens in your region, whatever this list says. CloudShare's help
page "Inbound Access with Port Filtering" has these ports for each region. When yours is not among them, use another port or ask
CloudShare's support.

RDP worked before, and stopped after somebody opened another port in CloudShare? This list is the reason: add 3389, or empty the
list.

## Toolbox

| Line | What it does |
| --- | --- |
| Check for updates | Shows whether there is a newer version and updates your copy if you want |
| Install the 'cyberlab' command and desktop shortcut | Puts a copy on this VM, so `cyberlab` starts it |
| Remove them | Takes the command, the copy and the shortcut away. Logs, support bundles and saved changes stay |
| Open the log folder | What the toolbox did on this VM |
| CloudShare support website | Opens the CloudShare help pages |
| About | Version, contact, address on GitHub |
| Windows Terminal font | The toolbox gives Windows Terminal the Consolas font. Here you can put the old font back |
| Make a support bundle | See below |
| Still switched on | Every change of the toolbox on this VM that can be put back and has not been. See below |

### Make a support bundle

Something is odd and you want the CyberLAB team to have a look? Choose **Toolbox > Make a support bundle** and press **M**. It
collects the logs and settings of this VM in one ZIP file, and then says where to send it. The page lists what goes in.

The Security and PowerShell logs can hold passwords that somebody typed, so they stay out unless you add them with **S**. Do
that only when the CyberLAB team asks for them.

![Make a support bundle](images/support-bundle.png)

**O** opens the folder so you can copy the file, and **D** deletes old bundles.

### Still switched on

You are about to save this VM as a template, or to hand it to somebody else? Open **Toolbox > 9 Still switched on** first, or
start it with `-Run StillOn`. The page lists every change of the toolbox on this VM that can be put back and has not been,
from all menus together. It only reads and changes nothing.

![Still switched on: three shared folders make this server more open, two other changes do not](images/still-switched-on.png)

The first line is the answer: either "Nothing is left", or how many changes are not put back and how many of them make the
server more open. A firewall rule, a shared folder and Remote Desktop with NLA off are examples of "more open". Those lines
come first.

What the toolbox cannot put back is not on the list: a new computer name, a domain that was built or joined, a new password,
a bigger C: drive.

Each line says what was changed, since when, by which account, and on which page you put it back. It starts like this:

| The line starts with | It means |
| --- | --- |
| Still on | The toolbox asked Windows just now. The firewall rule, the shared folder or the Remote Desktop setting is still there |
| Ended | It ended by itself, for example a folder that was shared until the restart |
| Changed since | Somebody removed it or switched it off without the toolbox |
| Not put back | The toolbox changed this and has not put it back. For most of these lines it does not ask Windows how the setting is now |
| Not checked | Windows gave no answer. Take it as more open, and press **R** |

Lines with "Ended" and "Changed since" stay on the list until you put them back on their page. That tidies up what is left.
For a shared folder it can matter: Windows opens its firewall for file sharing when a folder is shared, and does not close it
again when the share ends or somebody stops it. Such a line stays a warning and says so. Putting it back closes the firewall.

| Key | What it does |
| --- | --- |
| Up, Down | Go to another line. In a very small window they first show the rest of a long line |
| **Enter** | Opens the page where this change is put back. That page asks before it changes anything |
| **C** | Copies the list as text, for your notes about the template |
| **R** | Reads everything again |

With `-Classic` there is no highlighted line: type **O** and choose the change by its number.

The page lists what was done from this VM. Changes for the whole domain that were made from another server are listed on that
server. If the page says that the saved changes could not be read, do not take that for "nothing is left": start the toolbox
as administrator and look again. If it says that it cannot say that nothing is left, or "At least", a part of the saved
changes could not be read at all. The list can be too short then.

## Shared folders

Turns a server into a file server and gives people a drive letter for it. Open this menu on the server where the files should
be. A domain controller is fine, and nothing here needs a restart.

![The Shared folders menu](images/shared-menu.png)

| I want... | Choose |
| --- | --- |
| one drive for everybody in the domain | [S: drive for everyone](#s-drive-for-everyone) |
| a folder that only some people can open | [Folder for certain people](#folder-for-certain-people) |
| to hand over some files, just now | [Share a folder once](#share-a-folder-once) |
| to open a shared folder of another computer | [Connect to a shared folder](#connect-to-a-shared-folder) |
| to see what is shared, or to stop it | [What is shared now](#what-is-shared-now) |

### S: drive for everyone

1. Choose **S: drive for everyone**. The name, the letter and the folder are filled in. Change them if you like.
2. Choose whether people can change the files or only read them.
3. Choose **Set it up**, read the summary and press **Y**.

Everybody in the domain finds the drive in Explorer under **This PC** after the next sign-in on a computer of the domain.
People who get an account later get it too. Is it not there yet? Sign out and in once more.

### Folder for certain people

1. Say who it is for:
   - **A group**: who joins the group later gets in too.
   - **Everyone in an OU**.
   - **People I pick**: search by name and tick them.
2. Choose where it goes: a folder in S:, or a drive letter of its own, for example F: for Finance. Apart from administrators,
   nobody else can open it, and in S: nobody else even sees it. For a letter of its own, choose a folder that is not in S:,
   or everybody who has S: can still open it there.
3. Choose **Set it up**, read the summary and press **Y**.

![The summary before a folder is shared](images/shared-question.png)

Windows gives access to people and groups, not to an OU. So for an OU, and for people you pick, the toolbox makes a group in the
domain, for example "Share - HR". The summary tells you. If there is a group with exactly the people of the OU already, it uses
that one.

- The people must sign out and in once: a new group counts from then on.
- Somebody new in the OU? Choose **What is shared now**, then the folder, then **Update the people**.

### Share a folder once

For a quick hand-over between two computers, with or without a domain. Choose a folder and who may open it. The toolbox shows
the address, for example `\\SRV01\Drop box`. On the other computer, type that into Explorer or use
[Connect to a shared folder](#connect-to-a-shared-folder).

It ends by itself with the next restart of the server. With **Until** you can keep it until you stop it.

### Connect to a shared folder

Gives you a drive letter for a shared folder of another computer. It is only for you, on this computer.

1. Type the server's name or address, or the whole address like `\\SRV01\Finance`.
2. If the server asks who you are, type an account of that server, like `SRV01\Administrator`, or of its domain, like
   `LAB\Administrator`.
3. Pick the folder and a letter, and choose **Until I sign out** or **Every time I sign in**.

**The server does not answer, and you want to open port 445 in CloudShare?** Then enter all the other ports you need too, for
example 3389 for RDP. As soon as one port is entered there, all others are shut:
[CloudShare: the list of allowed ports](#cloudshare-the-list-of-allowed-ports).

### What is shared now

Everything that is shared from this server, what the domain hands out, and the drives you connected here.

![What is shared now](images/shared-now.png)

Press **Enter** on a line to stop sharing it, copy its address or update its people. **Stopping never deletes your files.**

Did you close a folder that was in S: before? When you stop that, everybody who has S: can open it again, with everything that is
in it by then. The question reminds you.

### Sample files for demos

Fills a new folder with the files of a made-up company, so that a data-protection (DLP) product has something to find. You find
the page twice, in the menus **Shared folders** and **Security and demo set-up**.

The company moves the staff of its clients to other countries. Its folders are full of contracts, payslips, invoices, scans,
mails, lists and logs, in Word, Excel, PowerPoint, PDF, pictures, text and more. A part of the files holds personal data of
made-up people from all over the world, such as passport, tax, health and bank numbers. The rest is ordinary paperwork.

**Make a set of files**

1. Press **C** and choose the place: a folder that is shared on this server, one of your drive letters, your Documents folder, or
   **Another folder...** to type one, like `D:\Data` or `\\FILESRV\Data`.
2. Give the new folder a name. The toolbox suggests "Company files". It is always a new folder: nothing that is there already is
   touched.
3. Choose how many files: **Small** (about 150 files), **Normal** (about 600 files) or **Large** (about 2,500 files). The menu
   says how much space each one needs, and one that does not fit cannot be chosen.
4. Choose the country of the company. Its offices and most of its staff are there. For a country that is not in the list, choose
   **Another country...** and type its two letters or its English name.
5. Read the summary and press **Y**.

A bar shows how far it is. **Esc** stops it, and the files made so far are deleted again. With `-Classic`, Ctrl+C does the same
and also ends the toolbox.

![A set of sample files is ready](images/sample-files.png)

**Show it with your product**

Scan the folder, or open, copy and send files from it. At the top of the folder lie two files for you:

- "What is in these files.xlsx" lists every file, how many numbers are in it and of which kinds. So you know what your product
  should find.
- "READ ME - these files are made up.txt" tells everybody who finds the folder what it is.

Take both out before the demo if you like. The toolbox still knows which files it made.

- Who can open the shared folder can open the new files too.
- The people are made up. A number can by chance be the same as a real one, but the person beside it is always made up.
- Use the files in labs only, and do not mix them with real ones.
- Does a program like OneDrive copy the place to a cloud? Then the new files go there too. The question before the start says so.
- "Some are missing" at the end? A security product stopped some files while they were written, here or on the file server.
  The set works without them.

**Delete a set**

Press **D**. The toolbox deletes only files that it made and nobody has changed, and then the folders that are empty. Files that
somebody changed or added stay, and you see how many there are. [Put it back](#put-it-back) does the same.

Could something not be deleted? Mostly a program has a file or a folder open. Close it, then press **D** again.

Was the window closed or the VM switched off while the files were made? Then the set stands on the page as unfinished, and
**D** deletes it.

Does the folder have another name or another place now? Give it back its old name and place first, then press **D**. The toolbox
deletes files only where it made them. Otherwise D only takes the set off the list, and you delete the folder yourself.

Is the server with the files switched off, or a drive not connected? Then D cannot delete them now: try again when it is back.
Is it gone for good, because the VM was deleted for example? D takes the set off the list, and nothing is deleted.

Without the menu: `cyberlab -Run SampleFiles`.

### Log who opens files

For a SIEM demo, or to answer "who deleted that file?" Press **A** and choose a folder. From then on this page shows who opened,
changed or deleted a file, when, and from which computer. **R** reads the page again.

![Who opened which file](images/file-log.png)

Windows writes this to its Security log. **H** shows what to collect with your SIEM. **X** switches the logging off again.

### Put a file on desktops

Puts one file (up to 20 MB) on the desktop of everybody in the domain, in a group or in an OU at their next sign-in, for example
the instructions for a workshop. For a new version of the file, put the old one back first.

- Choose a file that is not on a desktop itself, for example one in Documents.
- A file of the same name that somebody has on their desktop is replaced.
- Do not use it for secrets: everybody in the domain could read the file.

### Put it back

Undoes one thing from this menu, or everything at once. Files that people put into the folders stay. The sample files go, except
the ones somebody changed.

The drive letters and desktop files come from one Group Policy that belongs to the toolbox: "CyberLAB Toolbox - Shared folders".
Other policies are never changed. When nothing uses it any more, it is deleted.

## Security and demo set-up

This menu also has [Sample files for demos](#sample-files-for-demos), the same page as in the menu Shared folders.

### Security agent readiness

For the question "will the agent work on this VM?"

![Security agents on this computer](images/agents.png)

- **Agents, Defender and ports** shows the installed security agents, the state of Microsoft Defender and the ports security
  products use.
- **Check vendor cloud addresses**: copy the addresses from the vendor's documentation, choose **Paste from the clipboard**, then
  **Run the checks**. The toolbox says for each one whether this VM can reach it and, if not, what is in the way.
- **Proxy settings** shows the proxy of the browser and the one services use, and can copy the browser's proxy to the services.

![The result of the address check](images/cloud-addresses.png)

### Appliance sign-in (LDAP and LDAPS)

Firewalls, VPN gateways and MFA servers sign in to Active Directory. This menu tells you beforehand whether that will work,
and which values to type into the appliance. Use it on a domain controller if you can: on other computers some lines are
dimmed.

![Appliance sign-in check](images/ldap-check.png)

1. **Check appliance sign-in** shows whether the domain controllers accept unprotected sign-ins and whether LDAPS works.
2. **Connection card for the appliance** has everything to type into the appliance: servers, ports, base DN, filters. On a
   computer in a domain, pick the account and a group with **A** and **G**. Then copy (**C**) or save (**E**) the card.
3. **Test a sign-in** tries an account and its password over the encrypted connection.
4. No certificate yet? **Make a lab LDAPS certificate** creates one for this lab and saves the file the appliance needs.
5. **Record which machines sign in unprotected** shows you which devices still use plain LDAP. Let the devices sign in, then
   choose **Check appliance sign-in** again to see them.
6. **Allow LDAPS in** opens the firewall for this lab network only.

![The connection card](images/ldap-card.png)

### Security logging for SIEM

A fresh Windows server records much less than a SIEM or identity demo needs.

![What this server records now](images/logging.png)

- **What this server records now** compares the settings with what a demo needs.
- **Add missing audit settings** asks which demo it is (SIEM and EDR basics, firewall user mapping, Microsoft Defender for
  Identity, or all) and switches on only what is missing.
- **Record command lines** and **Record script blocks** store what people type and run. That can include passwords, so
  use them on lab VMs only.
- **Make the Security log bigger** keeps more history.

Is the PowerShell history part of your demo? Then start the toolbox before the demo, not during it, because it fills that log.

### Demo-ready desktop

Tick what you want and confirm: Server Manager stays closed, no "why did you shut down" question, no Edge welcome pages, file
name extensions and hidden files are visible, a folder with the lab tools on the desktop, and the Azure Arc set-up removed.

![Demo-ready desktop](images/demo-desktop.png)

### Last check before the demo

Open it five minutes before a customer session. Read-only: it changes no setting on the VM.

![Last check before the demo: one planned job is worth a look, everything else is ready](images/last-check.png)

The first line says **READY**, or how many things to look at. Below it is one line for each thing that can get in the way in
the next two hours:

| Line | What it tells you |
| --- | --- |
| Windows | When Windows started on this VM, and whether its clock was set forward since, as happens when a VM stood still and went on later |
| Restart | Is a restart waiting? Windows can ask for it in the middle of your session |
| Updates | Are updates set to install by themselves, by a policy or in `sconfig`, and when is the next time? |
| Defender scan | Is a scan planned in the next two hours? |
| Timed jobs | Which scheduled tasks start in the next two hours? |
| Busy now | Is the VM busy at this moment? |
| Services | Which services should run and do not? Services that Windows only starts when they are needed are left out |
| Clock | Does the clock agree with the domain? A domain refuses sign-ins when the clocks are too far apart: 5 minutes, unless the domain was set otherwise |
| Signed in | Is somebody else still signed in? |
| Screen | When does Windows lock the screen or switch it off? |

Lines marked `[WARN]` or `[FAIL]` are the ones to look at. `[ ?? ]` means that Windows gave no answer for that line: press
**R**. A line that could not be read never counts as fine, so the page does not say READY then.

| Key | What it does |
| --- | --- |
| Enter | Shows the lines as a list. Choose one, and the toolbox opens the page that deals with it, for example [Security agent readiness](#security-agent-readiness) or [Remote Desktop access](#remote-desktop-access), or asks whether to restart or to sync the clock. Where the toolbox has no page, it says what to do in Windows. With `-Classic` the key is **O** |
| W | Waits until the VM has been quiet for one minute, then beeps, says so and reads everything again. Handy just after the VM started. Any key stops the waiting. With `-Classic` no key stops it, and it gives up after 5 minutes |
| C | Copies the result, for a chat or a ticket |
| R | Reads everything again |

"Quiet" means: processor at 20 % or less, at most one request waiting for the disk, and at least 10 % of the memory free.

**What the page cannot see.** It shows what is planned and what is waiting. It cannot promise that nothing will happen:

- Windows gives no start time for its own maintenance. It starts when the VM has been idle for a while.
- If CloudShare suspends an idle environment, nothing inside the VM shows when. Look at the time left in CloudShare.
- If a port is entered in CloudShare's [list of allowed ports](#cloudshare-the-list-of-allowed-ports), only the ports in that list
  get in, and nothing inside the VM shows it.

The page remembers its last result, so the next check can say "Same as last time" or name what is new. That is the only thing
it writes: the file `C:\ProgramData\CyberLAB\last-check.json`. You can delete it at any time.

Without the menu: `cyberlab -Run LastCheck`.

### Event watch

You did something in a demo and want to know: did Windows record it? **Security and demo set-up > 6 Event watch** shows what
this VM wrote to its event logs in the last 15 minutes, one plain line per event, the newest first. Read-only: it changes no
setting on the VM and never clears a log.

![Event watch: a wrong password, a new user, a group change and a new service in plain words](images/event-watch.png)

It knows sign-ins and failed sign-ins, programs that started, what Microsoft Defender found, changes to accounts and groups,
new services and scheduled tasks, firewall rule changes, shared folders and files that were opened, PowerShell commands and
a cleared Security log. Below the events, "What this computer records now" says which of them Windows is not set to record.

The page shows who signed in and from where. Think of your audience before you open it on a shared screen.

| Key | What it does |
| --- | --- |
| Up, Down | Go to another line, and past the last line to "What this computer records now". Page Up, Page Down, Home and End do nothing on this page |
| T | Switches the time: 5, 15 or 60 minutes |
| L | Follows live: do your demo step and watch its line appear. Any key stops it, and it stops by itself after 30 minutes. With `-Classic` no key stops it: it follows for 60 seconds and then shows what arrived |
| F | Finds a name or a word, shows one kind of event only, or also shows what the page normally only counts |
| H | For the highlighted line: the log name, the event ID, the time in UTC and an XPath filter, to find the same event in your SIEM. With `-Classic` you type the number of the line |
| C | Copies the page as text, with the names and addresses on it |
| R | Reads everything again |

**Your step is not on the page?** Look for these words:

- **Not recorded**: Windows does not write this kind of event now, so your SIEM cannot get it from the event logs either.
  The line says why and, where there is a switch, which page has it, for example
  [Security logging for SIEM](#security-logging-for-siem) or [Log who opens files](#log-who-opens-files). If it says "The
  toolbox cannot switch this on", it names the setting in Windows. Once it is switched on, do your step again: Windows does
  not add what happened before.
- **Only in part**: Windows records some of it, and the line says which part.
- **Not here**: this kind of computer never writes the event. A failed sign-in to the domain is written by the domain
  controller only.
- **Not shown**: a server signs in services and computer accounts, starts programs and changes firewall rules of its own all
  day. The page only counts those, so that your step stands out. **F** shows them. A person's sign-in, with Remote Desktop or
  over the network, and every failed sign-in get a line of their own.
- **Left out**: what the toolbox window caused itself, for example the programs it starts. A wrong password that you test in
  the toolbox can be left out too, so show a failed sign-in outside it. The page says how many events that is.
- **could not be read**, **Not all**, **Starts later**, **Empty** or "At least": the page does not have everything, and says
  why. Do not take that for "nothing happened". For PowerShell commands, start the toolbox before your demo step, because
  [starting it fills that log](#security-logging-for-siem).

**Switched on** names the kinds that Windows is set to record. It does not say that such an event happened.

The page never shows a command line, the text of a script or the content of a scheduled task: a password can be in them. And
it shows what this VM recorded, not what arrived in your SIEM.

Without the menu: `cyberlab -Run EventWatch`.

## Changing your mind: put things back

You find **Put back** on the same page or in the same menu as the change. It shows what was changed and when, and asks first.
For shared folders, **Shared folders > Put it back** can undo everything of that menu at once.

Some things cannot be put back, for example a deleted recovery partition or virtual USB drive, a built domain, what AD Lab-prep
did, a changed password, an unlocked account and a signed-out session. So read the question before you say yes.

Putting the Azure Arc set-up back takes about ten minutes on Server 2025. Do it at the VM's desktop, not over SSH.

Not sure what is left? **Toolbox > Still switched on** lists every change that is not put back, with the page for each line.

## Start one job without the menu

`-Run` starts one job directly. This is handy for a shortcut or for your own notes:

```powershell
powershell -ExecutionPolicy Bypass -File .\CyberLAB-quickstart.ps1 -Run Overview
powershell -ExecutionPolicy Bypass -File .\CyberLAB-quickstart.ps1 -Run Country -Country AU -City Perth
```

| Menu | Names for `-Run` |
| --- | --- |
| Domain | `DomainBuild`, `DomainJoin`, `DomainAddDC`, `DomainHealth` |
| System overview | `Overview` |
| Disk, USB, name | `ExpandDisk`, `Usb`, `Rename` |
| Accounts and sign-in | `Password`, `Expiry`, `SignInCheck`, `RemoteDesktop`, `ForceRDP` |
| Country and time zone | `Country`, `TimeZone` |
| Network and firewall | `NetCheck`, `AllowPing`, `RemovePing`, `Scan` |
| Shared folders | `ShareDrive`, `ShareFolder`, `ShareOnce`, `ShareConnect`, `SharedNow`, `SampleFiles`, `FileLog`, `DesktopFile`, `ShareUndo` |
| Security and demo set-up | `AgentCheck`, `Ldap`, `SecurityLogging`, `DemoDesktop`, `LastCheck`, `EventWatch`, `SampleFiles` |
| Toolbox | `Update`, `Install`, `Uninstall`, `SupportBundle`, `StillOn`, `CloudShareHelp`, `About` |

| Option | What it does |
| --- | --- |
| `-Classic` | Simple numbered lists instead of the full-screen menus |
| `-Ascii` | Plain characters instead of drawn frames |
| `-NoUpdateCheck` | Do not look for a newer version at the start |
| `-Country`, `-City` | With `-Run Country`: a name or code (`AU`, `Germany`) and a city if the country has several time zones |
| `-Keyboard Add` or `Leave` | With `-Run Country`: offer the country's keyboard too, or leave the keyboards alone |

With the `cyberlab` command it is shorter: `cyberlab -Run Overview`.

The numbers of version 1 still work: `-option 5` opens the virtual USB drive, and
`-option 5 -action create -sizeInMB 4096` (or `plugin`, `unplug`, `delete`, `status`) works without any menu. The old
`disconnect` now only unplugs the drive; `delete` removes it.

## If something goes wrong

- **The screen does not move any more.** Press **Esc**. A click into the window can pause it.
- **"Running scripts is disabled on this system."** Use one of the lines from [Start it](#start-it) exactly as written.
- **The toolbox says it needs an administrator.** Say yes and it opens a new window with administrator rights.
- **Windows is slow after a restart.** Some pages then wait up to half a minute for an answer from Windows and say so. Try
  again after a minute or two.
- **RDP does not connect.** Open the VM's console and use [Force Remote Desktop on](#force-remote-desktop-on).
- **A new drive letter does not show up.** The person must sign out and in on a computer of the domain, sometimes twice.
- **"You do not have permission" on a shared folder.** The person must sign out and in once after they got access.
- **AD Lab-prep did not open.** Check that the VM has internet, then try again.
- **"ActiveDirectory module not found" in the window of AD Lab-prep.** Run it on the domain controller instead.
- **An error you do not understand.** The message says what happened and often what you can do. The details are in the log
  (**Toolbox > Open the log folder**). Passwords you type into the toolbox are never written to it.
- **Still stuck?** [Make a support bundle](#make-a-support-bundle) and send it to hayden.loader@nextgen.group, with
  lab-support@nextgen.group on CC.
