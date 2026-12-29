# Sample files for demos

Hundreds of realistic files of a made-up company, with personal data from all over the world. Use them to show how a product finds,
blocks, labels or protects sensitive data (DLP), to fill a file share, or to give a search, a backup or a SIEM something to work with.

![Some files of a set: payslip, German form, visitor list, passport copy, screenshot and receipt](images/sample-files-look.png)

| At a glance | |
| --- | --- |
| Files in one set | About 150, 600 or 2,500, in hundreds of folders |
| Types of files | 28: Word, Excel, PowerPoint, PDF, scans, photos, mails, contacts, calendars, exports, logs and more |
| Personal data | 970 kinds of numbers from 129 countries. Every set has all of them, also a small one |
| Languages | English, with forms in German, French, Spanish, Italian, Portuguese, Polish, Japanese and more |
| How long it takes | Mostly 15 to 30 seconds. A large set takes one to two minutes |
| What it needs | Nothing extra: no internet and no Office |

You find the page in the menus **Shared folders** and **Security and demo set-up**. `cyberlab -Run SampleFiles` opens it directly.

On this page:

- [Make a set](#make-a-set)
- [What is in a set](#what-is-in-a-set)
- [Which personal data is in it](#which-personal-data-is-in-it)
- [What is in these files.xlsx](#what-is-in-these-filesxlsx)
- [Ideas for a demo](#ideas-for-a-demo)
- [Which numbers for which country](#which-numbers-for-which-country)
- [Good to know](#good-to-know)
- [Delete a set](#delete-a-set)

## Make a set

1. Press **C** and choose the place: a folder that is shared on this server, a drive letter that leads to another computer, your
   Documents folder, or **Another folder...** to type one that is there already, like `D:\Data` or `\\FILESRV\Data`.
2. Give the new folder a name. The toolbox suggests "Company files". It is always a new folder: nothing that is there already is
   touched.
3. Choose how many files: **Small** (about 150 files), **Normal** (about 600 files) or **Large** (about 2,500 files). The menu
   says how much space each one needs, and one that does not fit cannot be chosen.
4. Choose the country of the company. Its head office and many of its staff are there, and more files have the numbers of that
   country. For a country that is not in the list, choose **Another country...** and type its two letters or its English name.
5. Read the summary and press **Y**.

A bar shows how far it is. **Esc** stops it, and the files made so far are deleted again. With `-Classic`, Ctrl+C does the same
and also ends the toolbox.

![A set of sample files is ready](images/sample-files.png)

You can make as many sets as you like, for example one for Australia and one for Germany. Every set has its own people and numbers.

## What is in a set

The company moves the staff of its clients to other countries. That is why its folders are full of passports, permits, contracts and
numbers from everywhere.

| Folder | What lies in it |
| --- | --- |
| Archive | Old case folders as ZIP files |
| Facilities | Visitor lists, access lists, cars and parking, floor plans, office pictures, the lease |
| Finance | Payroll, payment runs, card transactions, bank exports, invoices, receipts, expense claims, budget, tax |
| Global Mobility | One folder for each person who moves, with one or more papers: passport copy, form, permit, health check, mail. Also lists of all cases, and guides for the new cities |
| Human Resources | Employee files, payslips, contracts, applications, sick notes, leave, training, policies |
| IT | Accounts, phones and laptops, settings files, database exports, logs, tickets, screenshots |
| Legal | Contracts, powers of attorney, data-protection requests, data incidents, disputes |
| Management | Board papers, minutes, reports, emergency plan |
| Marketing | Brochures, newsletters, press releases, events, surveys |
| Operations | Contacts, calendars, housing, removals, travel desk, personal notes |
| Projects | Plans, status slides, photos of whiteboards |
| Sales | Clients, proposals, pipeline |

It looks like a file server that people have used for years: old versions, copies like "- Copy" and "_v2_FINAL", forgotten files
in archive folders, scans that lie crooked, and dates of the last few years.

The papers fit together. A person has the same numbers, birthday, address and case manager in every file: on the passport copy, in the
form, in the mail to the landlord and on the invoice.

**The types of files**

| | |
| --- | --- |
| Documents | `.docx` `.odt` `.rtf` `.pdf` `.txt` `.md` `.html` |
| Tables | `.xlsx` `.ods` `.csv` `.tsv` |
| Slides | `.pptx` `.odp` |
| Pictures and photos | `.jpg` `.png` `.tif` `.gif` `.bmp` `.svg` |
| Mails, contacts, calendars | `.eml` `.vcf` `.ics` |
| Exports, settings, logs | `.json` `.xml` `.sql` `.ini` `.log` |
| Archives | `.zip` |

Some of the PDF files are scans: they hold only a picture of the page, as from an office scanner. The list calls them "scan".

## Which personal data is in it

More than half of the files hold personal data. The rest is ordinary paperwork, so you can also show that a product leaves it
alone.

| Group | For example |
| --- | --- |
| Passports | Passport numbers of all 129 countries, in lists, forms, mails and on passport copies |
| Identity cards | Aadhaar (India), NRIC (Singapore), Emirates ID, national numbers of most other countries |
| Tax and social security | TFN (Australia), SSN (United States), National Insurance number (United Kingdom), My Number (Japan) |
| Health | Medicare (Australia), NHS number (United Kingdom), health cards of Canada, sick notes and medical reports |
| Driver licences | One kind for each state of Australia, for 16 states of the United States and for all of Canada |
| Bank accounts | IBAN, BSB and account number, routing number, sort code, SWIFT code |
| Payment cards | Visa, Mastercard, American Express, Discover, JCB, Diners Club, UnionPay, Maestro |
| Visas and permits | Visa grant numbers, residence cards, work permits, green card receipts |
| Companies | VAT numbers, ABN and ACN, company registers |
| Devices and cars | Phones (IMEI), SIM cards, network cards (MAC address), vehicle numbers (VIN), number plates |
| Secrets of IT | Passwords, API keys, access keys, tokens |
| Around the numbers | Names, addresses, birthdays, phone numbers, mail addresses, salaries, diagnoses |

Every number has the form that is used in its country, with the right check digit where there is one. So a product that checks
numbers takes them seriously. [This list](#which-numbers-for-which-country) shows all kinds, country by country.

Many names also stand in their own letters, such as Arabic, Chinese or Cyrillic.

## What is in these files.xlsx

This list lies at the top of every set. It tells you what your product should find. It has two sheets.

**Files** has one line for each file:

| Column | What it says |
| --- | --- |
| File, Type, Date | Which file it is |
| Personal data | **much**: numbers, health, pay or whole lists of people. **some**: a few details or numbers, lists of suppliers, or notes and settings with passwords. **none**: nothing about people except names of colleagues |
| Numbers | How many numbers are in the file |
| Kinds | Which ones, and how often. `AU.tfn x1, *.visa x2` is one Australian tax file number and two Visa cards |

A code begins with the two letters of the country. A star stands for all countries. `plain` marks numbers that follow no fixed rule in
their country, such as some driver licence numbers: a product can only find those by the words beside them.

**Kinds** explains every code: the country, what the number is, in how many files it is, and how often.

Some things you can do with it:

- **Find files for your country.** Filter the column Kinds for the letters of the country, like `NZ.` or `DE.` The country of the
  company has the most files. The rare numbers of other countries are often only in the lists in `Global Mobility\Registers`.
- **Compare.** Scan the folder with your product, then look file by file: did it find something in each file that has numbers? The
  exact count can differ, because a number can stand twice in a file.
- **Test whether your product reads pictures.** Filter the column Type for scan, jpg, png and tif. The numbers in them are counted
  too.
- **Test false alarms.** Filter the column Personal data for "none" and the column Numbers for 0. Files with "none" and numbers are
  about companies, like a payment run with their bank accounts.

Names, addresses, birthdays, phone numbers and mail addresses are not counted. When your product finds them, it is right.

"READ ME - these files are made up.txt" lies beside the list and tells everybody who finds the folder what it is. Take both files
out before a demo if you like: the toolbox still knows which files it made. The files themselves also say that they are made up:
text and settings files in their last line, Office and PDF files in their properties.

## Ideas for a demo

Every set has these folders, and these things are in them. Three things to know first:

- `...` stands for the name of a person or for a year. Not everybody has every folder: filter the column File of the list for its
  name, for example Medical.
- In a small set many of these folders hold only one file, often about somebody from another country. Make a normal set to show
  more.
- Some files are only pictures. A product that cannot read pictures finds nothing in them.

| To show | Use |
| --- | --- |
| Which numbers your product knows: two Excel files, each with all 970 kinds | `Global Mobility\Registers` |
| Passports and identity cards as photos and scans | `Global Mobility\Cases\...\Documents` |
| A list of visitors with identity numbers, scanned | `Facilities\Reception` |
| Payslips | `Human Resources\Payroll` |
| Salaries and bank accounts of all staff | `Finance\Payroll` |
| Payment cards | `Finance\Banking\Company cards`. Mostly as pictures: `Finance\Accounts receivable\Card payments` |
| Health data | `Global Mobility\Cases\...\Medical`. Mostly as pictures: `Human Resources\Leave\...\Medical certificates` |
| Mails with a passport copy attached | `Global Mobility\Cases\...\Mail` |
| Job applications, also as mails with a CV attached | `Human Resources\Recruitment` |
| Forms in other languages | `Global Mobility\Cases\...\Forms`. In French also `...\School`, in Japanese `...\Medical` |
| Passwords and card numbers that somebody wrote down | `Operations\Travel desk\Internal` |
| Passwords and keys in settings files | `IT\Configuration` |
| A database export | `IT\Databases\Export` |
| Data for another program (XML, JSON, CSV or Excel) | `IT\Interfaces` |
| A screenshot of customer data | `IT\Service desk\Screenshots` |
| Personal data inside a ZIP file | `Archive` |
| Files with "Confidential" at the bottom of the page | `Human Resources\Employee files` |
| Everything about one person, as for a data request | Search the set for a case number out of a folder name in `Global Mobility\Cases`, like GM-25-12345. The person is also in reports and database exports, and often in calendars, contacts or bank transfers |
| Ordinary paperwork: names of colleagues, but no numbers of people | `Human Resources\Policies`, `Management\Minutes` and `Marketing\Press` |

And with other pages of the toolbox:

- **Will the agent of your product work on this VM?** [Security agent readiness](GUIDE.md#security-agent-readiness) tells you.
- **A folder that too many people can open.** Make the set in the folder that everybody has as
  [S: drive](GUIDE.md#s-drive-for-everyone).
- **Who opened the payroll list?** Switch on [Log who opens files](GUIDE.md#log-who-opens-files) for the folder, open a file as
  somebody else, and look.

Do one full rehearsal before your demo. Products differ in which numbers they know, and many look for words like "passport" beside
the number as well.

## Which numbers for which country

33 kinds are the same everywhere: the payment cards, the numbers of phones, computers and cars, SWIFT codes, numbers of securities,
companies (LEI) and shipping containers, addresses of crypto wallets, passwords and keys. All others belong to a country. Click a
region to open its list.

<!-- countries: begin -->

<details>
<summary>Australia, New Zealand and the Pacific: 4 countries</summary>

| Country | Kinds | Numbers of |
| --- | --- | --- |
| Australia | 31 | Passport number; Tax file number (TFN); Member number of a superannuation fund; Medicare card number; Medicare card number with individual reference number; Individual healthcare identifier (IHI); Veterans' Affairs file number (DVA card); Participant number of the disability insurance scheme (NDIS); Driver licence number (New South Wales, Victoria, Queensland, Western Australia, South Australia, Tasmania, Australian Capital Territory, Northern Territory); Card number on a driver licence (New South Wales); Bank account (BSB and account number); Visa grant number; Transaction reference number of a visa application (TRN); ImmiCard number; Australian business number (ABN); Australian company number (ACN); Unique student identifier (USI); Centrelink customer reference number (CRN); Director identification number (director ID); Working with children check (New South Wales); Working with children check (Victoria); Blue card, working with children (Queensland); Medicare provider number (doctors); Registration of a health practitioner (AHPRA) |
| Fiji | 4 | Passport number; Tax identification number (TIN); Bank account number; VAT registration number (TIN of a company) |
| New Zealand | 10 | Passport number; Inland Revenue number (IRD number); National Health Index number (NHI); National Health Index number, new form (NHI); Driver licence number; Bank account; GST number; New Zealand business number (NZBN); Company number (Companies Office); National student number (NSN) |
| Papua New Guinea | 5 | Passport number; Taxpayer identification number (TIN); Bank account (branch number and account number); GST registration number (TIN of a company); Company registration number (IPA) |

</details>

<details>
<summary>Asia: 22 countries</summary>

| Country | Kinds | Numbers of |
| --- | --- | --- |
| Bangladesh | 7 | Passport number; National identity card number (smart card, 10 digits); National identity card number (older card, 17 digits); Taxpayer identification number (e-TIN); Bank account number; Business identification number (BIN); Registration number of a company |
| Brunei | 5 | Passport number; Identity card number (IC); Bank account number; Identity card number of a temporary resident (green IC); Company registration number (ROCBN) |
| Cambodia | 6 | Passport number; Khmer identity card number; Tax identification number (TIN); Bank account number; VAT number of a company (VATTIN); Commercial registration number |
| China | 8 | Passport number; Exit-entry permit for Hong Kong and Macao; Permit for travelling to Taiwan; Resident identity card number; Bank account number (number of the debit card); Number of the permanent resident ID card for foreigners; Unified social credit code (also the taxpayer number); Business registration number |
| Hong Kong | 6 | Passport number; Mainland travel permit for Hong Kong residents (home return permit); Identity card number (HKID); Bank account number (bank code, branch code, account); Business registration number; Company number in the Companies Registry |
| India | 14 | Passport number; Aadhaar number (UID); Aadhaar virtual ID (VID); Permanent account number (PAN); Universal account number of the provident fund (UAN); Health account number (ABHA); Employees' state insurance number (ESIC); Driving licence number; Bank account (IFSC and account number); Voter identity card number (EPIC); Goods and services tax number (GSTIN); Corporate identification number (CIN); Tax deduction account number (TAN); Ration card number |
| Indonesia | 9 | Passport number; Identity card number (NIK, KTP); Taxpayer number (NPWP); Member number of the workers' insurance (KPJ); Health insurance card number (BPJS); Driving licence number (SIM); Bank account number; Taxpayer number of a company (NPWP); Business identification number (NIB) |
| Japan | 11 | Passport number; My Number (individual number); Resident record code (juminhyo code); Basic pension number; Employment insurance number; Health insurance, number of the insurer; Driver licence number; Bank account (bank code, branch code, account number); Residence card number; Registration number for invoices (consumption tax); Corporate number |
| Laos | 5 | Passport number; Taxpayer identification number (TIN); Bank account number; VAT registration number (TIN of a company); Enterprise registration number |
| Macao | 6 | Passport number; Mainland travel permit for Macao residents; Resident identity card number (BIR); Bank account number; Taxpayer number of a company; Commercial register number |
| Malaysia | 7 | Passport number; Identity card number (NRIC, MyKad); Income tax number (TIN); Member number of the provident fund (EPF); Bank account number; Sales and service tax registration number (SST); Company registration number (SSM) |
| Mongolia | 4 | Passport number; Register number of a citizen; Bank account (IBAN); Register number of a company |
| Myanmar | 4 | Passport number; National registration card number (NRC); Bank account number; Company registration number |
| Nepal | 8 | Passport number; Number of the citizenship certificate; National identity number (NIN); Permanent account number (PAN); Driving licence number; Bank account number; VAT registration number (same series as the PAN); Company registration number |
| Pakistan | 7 | Passport number; Computerised national identity card number (CNIC); Identity card number of overseas Pakistanis (NICOP); National tax number (NTN); Bank account (IBAN); Sales tax registration number (STRN); Company registration number (SECP) |
| Philippines | 12 | Passport number; PhilSys number (national ID); Common reference number of the UMID card; Taxpayer identification number (TIN); Social security number (SSS); Business partner number of the GSIS; Member number of the housing fund (Pag-IBIG MID); PhilHealth identification number (PIN); Driver's license number; Bank account number; VAT registration number (TIN of a company); SEC registration number |
| Singapore | 7 | Passport number; National registration identity card number (NRIC); Driving licence number (the same as the NRIC number); Bank account number (bank code, branch code, account); Foreign identification number (FIN); GST registration number; Unique entity number (UEN) |
| South Korea | 8 | Passport number; Resident registration number (RRN); Number of the health insurance card; Driver's licence number; Bank account number; Foreigner registration number (ARN); Business registration number (BRN); Corporate registration number |
| Sri Lanka | 8 | Passport number; National identity card number (NIC, since 2016); National identity card number (NIC, older form); Taxpayer identification number (TIN); Driving licence number; Bank account number (bank code, branch code, account); VAT registration number; Company registration number |
| Taiwan | 7 | Passport number; National identification number; National health insurance card number; Bank account number (bank code and account); Resident certificate number (ARC, form until 2020); Unified ID number of foreign residents (since 2021); Unified business number |
| Thailand | 6 | Passport number; National identification number; Driving licence number; Bank account number; Identification number of a foreign resident (pink card); Taxpayer number of a company |
| Vietnam | 9 | Passport number; Citizen identity card number (CCCD); Identity card number (CMND, older card); Personal tax code (MST); Social insurance number; Health insurance card number; Driving licence number; Bank account number; Tax code of a company (MST) |

</details>

<details>
<summary>Western, northern and southern Europe: 23 countries</summary>

| Country | Kinds | Numbers of |
| --- | --- | --- |
| Austria | 10 | Passport number; Identity card number; Source identification number (Stammzahl); Number in the central register of residents (ZMR); Tax number; Social security number; Driving licence number; Bank account (IBAN); VAT number (UID); Company register number (FN) |
| Belgium | 8 | Passport number; National number; Identity card number (eID); Driving licence number; Bank account (IBAN); Number of foreign workers who are not in the national register (BIS number); VAT number; Enterprise number (KBO) |
| Cyprus | 8 | Passport number; Identity card number; Tax identification code (TIC); Driving licence number; Bank account (IBAN); Company registration number (HE); VAT number; Vehicle registration number |
| Denmark | 8 | Passport number; Civil registration number (CPR); Driving licence number; Bank account (IBAN); Bank account (registration and account number); Company registration number (CVR); VAT number (momsnummer); Vehicle registration number |
| Estonia | 8 | Passport number; Personal identification code (isikukood); Identity card number; Driving licence number; Bank account (IBAN); Company registration code (registrikood); VAT number (KMKR); Vehicle registration number |
| Finland | 10 | Passport number; Personal identity code (henkilotunnus); European health insurance card number; Driving licence number; Bank account (IBAN); Business ID (Y-tunnus); VAT number (arvonlisaveronumero); Tax number for building sites (veronumero); Electronic client identifier (SATU); Vehicle registration number |
| France | 15 | Passport number; National identity card number; National identity card number (card since 2021); Tax identification number (SPI); Social security number (NIR); Number of the health insurance card (carte Vitale); Driving licence number; Driving licence, number of the card; Bank account (IBAN); Bank account (RIB); Number of a foreign national (AGDREF); VAT number; Company number (SIREN); Number of an establishment (SIRET); National student number (INE) |
| Germany | 15 | Passport number; Identity card number; Tax identification number (IdNr); Tax number of a tax office (Bavaria, North Rhine-Westphalia, Berlin); Social security number (pension insurance); Health insurance number; Driving licence number; Bank account (IBAN); Residence permit, number of the card; Number in the central register of foreigners (AZR); VAT number (USt-IdNr); Business identification number (W-IdNr); Commercial register number |
| Greece | 9 | Passport number; Identity card number; Tax registry number (AFM); Social security number (AMKA); Driving licence number; Bank account (IBAN); Business register number (GEMI); VAT number (AFM); Vehicle registration number |
| Iceland | 8 | Passport number; National identification number (kennitala); Driving licence number; Bank account (IBAN); Bank account number; Company identification number (kennitala); VAT number (VSK); Vehicle registration number |
| Ireland | 10 | Passport number; Passport card number; Personal public service number (PPS number); Personal public service number since 2013 (PPS number); Driving licence number; Driver number (field 4d of the driving licence); Bank account (IBAN); Eircode (postal code of one address); VAT number; Company number (CRO) |
| Italy | 9 | Passport number; Tax code (codice fiscale); Electronic identity card number (CIE); Health insurance card number (tessera sanitaria); Driving licence number; Bank account (IBAN); VAT number (partita IVA); Business register number (REA); Vehicle registration number |
| Latvia | 9 | Passport number; Personal code (personas kods); Personal code given since 2017 (personas kods); Identity card number; Driving licence number; Bank account (IBAN); Company registration number; VAT number (PVN); Vehicle registration number |
| Lithuania | 8 | Passport number; Personal code (asmens kodas); Identity card number; Driving licence number; Bank account (IBAN); Company code (imones kodas); VAT number (PVM); Vehicle registration number |
| Luxembourg | 8 | Passport number; National identification number (matricule); Identity card number; Driving licence number; Bank account (IBAN); VAT number; Trade and companies register number (RCS); National number of a company (matricule) |
| Malta | 10 | Passport number; Identity card number; Tax identification number (TIN); Tax identification number (companies, foreigners); Residence card number; Driving licence number; Bank account (IBAN); Company registration number; VAT number; Vehicle registration number |
| Netherlands | 10 | Passport number; Citizen service number (BSN); Identity card number; Driving licence number; Bank account (IBAN); Number of a foreign national (V-number); VAT number; Chamber of commerce number (KvK); Tax number of a legal entity (RSIN); Education number |
| Norway | 11 | Passport number; National identity number (fodselsnummer); D-number (people without a permanent address); Driving licence number; Bank account (IBAN); Bank account number (kontonummer); Immigration number (DUF number); Temporary patient number (felles hjelpenummer); Organisation number (organisasjonsnummer); VAT number (MVA); Vehicle registration number |
| Portugal | 11 | Passport number; Citizen card number (cartao de cidadao); Tax identification number (NIF); Social security number (NISS); National health service number (SNS); Driving licence number; Bank account (IBAN); Bank account number (NIB); Company number (NIPC); VAT number; Vehicle registration number |
| Spain | 15 | Passport number; National identity document (DNI); Support number of the identity card (IDESP); Tax identification number (NIF); Social security number (NUSS); Health card number (CIP-SNS); Foreigner's identification number (NIE); Support number of the residence card (TIE); Driving licence number; Bank account (IBAN); Bank account code (CCC); Company tax number (CIF); VAT number (NIF-IVA); Cadastral reference of a property; Vehicle registration number |
| Sweden | 10 | Passport number; Personal identity number (personnummer); Coordination number (samordningsnummer); Tax identification number (personnummer); Driving licence number; Bank account (IBAN); Bankgiro number; Company registration number (organisationsnummer); VAT number (momsregistreringsnummer); Vehicle registration number |
| Switzerland | 9 | Passport number; Identity card number; Social security number (AHV number); Number of the health insurance card; Driving licence number; Bank account (IBAN); Number of a foreign national (ZEMIS); VAT number; Business identification number (UID) |
| United Kingdom | 20 | Passport number; National Insurance number (NINO); Unique taxpayer reference (UTR); NHS number; Community Health Index number (Scotland); Health and care number (Northern Ireland); Driving licence number; Driving licence number (Northern Ireland); Bank account (sort code and account number); Bank account (IBAN); Electoral roll number; Certificate of sponsorship for a work visa (CoS); Share code for the right to work; Biometric residence permit (BRP, cards until the end of 2024); VAT number; Company number (Companies House); PAYE reference of an employer; Unique pupil number (UPN); Unique learner number (ULN); DBS certificate number (criminal record check) |

</details>

<details>
<summary>Eastern Europe, the Caucasus and Central Asia: 22 countries</summary>

| Country | Kinds | Numbers of |
| --- | --- | --- |
| Albania | 5 | Passport number; Personal identification number (NID); Identity card number; Bank account (IBAN); Company tax number (NIPT) |
| Armenia | 4 | Passport number; Public services number (PSN); Identity card number; Company taxpayer number (TIN) |
| Azerbaijan | 6 | Passport number; Personal identification number (FIN); Identity card number; Taxpayer number of a person (VOEN); Bank account (IBAN); Company taxpayer number (VOEN) |
| Belarus | 5 | Passport number; Personal identification number; Taxpayer number of a person (UNP); Bank account (IBAN); Company taxpayer number (UNP) |
| Bosnia and Herzegovina | 6 | Passport number; Unique master citizen number (JMB); Identity card number; Bank account (IBAN); Company identification number (JIB); VAT number (PDV broj) |
| Bulgaria | 8 | Passport number; Uniform civil number (EGN); Identity card number; Driver licence number; Personal number of a foreigner (LNCh); Bank account (IBAN); VAT number (DDS); Company number (EIK) |
| Croatia | 8 | Passport number; Personal identification number (OIB); Identity card number (osobna iskaznica); Pension insurance number (HZMO); Health insurance number (MBO); Driver licence number; Bank account (IBAN); VAT number (PDV) |
| Czechia | 8 | Passport number; Birth number (rodne cislo); Identity card number; Driver licence number; Bank account (IBAN); Bank account (prefix, number and bank code); VAT number (DIC); Company number (ICO) |
| Georgia | 4 | Passport number; Personal number; Bank account (IBAN); Company identification code |
| Hungary | 10 | Passport number; Personal identifier (szemelyi azonosito); Identity card number; Tax identification number (adoazonosito jel); Social security number (TAJ); Driver licence number; Bank account (IBAN); VAT number (EU); Company tax number (adoszam); Company register number (cegjegyzekszam) |
| Kazakhstan | 5 | Passport number; Individual identification number (IIN); Identity card number; Bank account (IBAN); Business identification number (BIN) |
| Moldova | 4 | Passport number; State identification number (IDNP); Bank account (IBAN); Company tax number (IDNO) |
| Montenegro | 4 | Passport number; Unique master citizen number (JMBG); Bank account (IBAN); Company tax number (PIB) |
| North Macedonia | 5 | Passport number; Unique master citizen number (EMBG); Bank account (IBAN); Company tax number (EDB); VAT number (DDV broj) |
| Poland | 10 | Passport number; Personal number (PESEL); Identity card number (dowod osobisty); Tax identification number (NIP); Tax identification number of a private person (PESEL); Driver licence number; Bank account (IBAN); VAT number (NIP); Statistical number of a company (REGON); Court register number of a company (KRS) |
| Romania | 8 | Passport number; Personal numeric code (CNP); Identity card, series and number; Driver licence number; Bank account (IBAN); VAT number (cod TVA); Company registration code (CUI); Trade register number |
| Russia | 9 | Passport number (for travel abroad); Internal passport number; Taxpayer number (INN); Insurance number of the pension fund (SNILS); Health insurance policy (OMS); Driver licence number; Bank account (BIK and account number); Company taxpayer number (INN); State registration number of a company (OGRN) |
| Serbia | 9 | Passport number; Unique master citizen number (JMBG); Identity card number; Health insurance number (LBO); Driver licence number; Bank account (IBAN); Bank account (domestic form); Company tax number (PIB); Company registration number (MB) |
| Slovakia | 8 | Passport number; Birth number (rodne cislo); Identity card number; Tax identification number (DIC); Driver licence number; Bank account (IBAN); VAT number (IC DPH); Company number (ICO) |
| Slovenia | 9 | Passport number; Unique master citizen number (EMSO); Identity card number; Tax number (davcna stevilka); Health insurance number (ZZZS); Driver licence number; Bank account (IBAN); VAT number (ID za DDV); Company registration number (maticna stevilka) |
| Ukraine | 7 | Passport number (for travel abroad); Passport number (identity card); Number in the demographic register (UNZR); Taxpayer number (RNOKPP); Driver licence number; Bank account (IBAN); Company code (EDRPOU) |
| Uzbekistan | 4 | Passport number; Personal identification number (PINFL); Taxpayer number (STIR); Company taxpayer number (STIR) |

</details>

<details>
<summary>Middle East and Africa: 35 countries</summary>

| Country | Kinds | Numbers of |
| --- | --- | --- |
| Algeria | 5 | Passport number; Tax identification number (NIF); Bank account (RIB); Tax identification number of a company (NIF); Commercial register number (RC) |
| Angola | 4 | Passport number; Identity card number (BI); Bank account (IBAN); Tax number of a company (NIF) |
| Bahrain | 5 | Passport number; Personal number (CPR); Bank account (IBAN); VAT account number; Commercial registration number (CR) |
| Botswana | 3 | Passport number; National identity number (Omang); Company number (UIN) |
| Cameroon | 5 | Passport number; Taxpayer number (NIU); Bank account (RIB); Taxpayer number of a company (NIU); Trade register number (RCCM) |
| Egypt | 5 | Passport number; National ID number; Tax registration number; Bank account (IBAN); Tax registration number of a company |
| Ethiopia | 4 | Passport number; National ID (Fayda, FIN); Taxpayer identification number (TIN); Taxpayer number of a company (TIN) |
| Ghana | 7 | Passport number; Ghana Card number; Tax identification number (TIN); Social security number (SSNIT); Health insurance number (NHIS); Voter ID number; Tax number of a company (TIN) |
| Iran | 4 | Passport number; National code (Code Melli); Bank account (Sheba, IBAN); Company national ID (Shenase Melli) |
| Iraq | 3 | Passport number; National card number; Bank account (IBAN) |
| Israel | 6 | Passport number; Identity number (Teudat Zehut); Bank account (bank, branch, account); Bank account (IBAN); VAT dealer number (Osek Murshe); Company number (H.P.) |
| Ivory Coast | 5 | Passport number; National identification number (NNI); Bank account (RIB); Taxpayer account number (NCC); Trade register number (RCCM) |
| Jordan | 4 | Passport number; National number; Bank account (IBAN); Tax number of a company |
| Kenya | 7 | Passport number; National ID number; KRA PIN (tax number); Health insurance number (NHIF); Alien ID card number; KRA PIN of a company; Company registration number |
| Kuwait | 4 | Passport number; Civil ID number; Bank account (IBAN); Tax number of a company |
| Lebanon | 4 | Passport number; Identity card number; Bank account (IBAN); VAT registration number |
| Libya | 3 | Passport number; National number; Bank account (IBAN) |
| Mauritius | 6 | Passport number; National identity number (NID); Tax account number (TAN); Bank account (IBAN); Tax number of a company (TAN); Business registration number (BRN) |
| Morocco | 6 | Passport number; National identity card (CNIE); Tax identifier (IF); Bank account (RIB); Company identifier (ICE); Social security number (CNSS) |
| Mozambique | 6 | Passport number; Identity card number (BI); Tax number (NUIT); Bank account (NIB); Tax number of a company (NUIT); Company register number (NUEL) |
| Namibia | 3 | Passport number; Identity number; Company registration number |
| Nigeria | 10 | Passport number; National identification number (NIN); Tax ID (TIN); Bank account (NUBAN); Bank verification number (BVN); Driver licence number; Voter identification number (VIN); Tax number of a company (FIRS TIN); Company registration number (RC); Pension account number (RSA PIN) |
| Oman | 6 | Passport number; Civil number (identity card); Bank account (IBAN); VAT number (VATIN); Tax card number (TIN); Commercial registration number (CR) |
| Qatar | 5 | Passport number; Identity card number (QID); Bank account (IBAN); Tax identification number (TIN); Health card number |
| Rwanda | 4 | Passport number; National ID number; Taxpayer identification number (TIN); Taxpayer number of a company (TIN) |
| Saudi Arabia | 6 | Passport number; National ID number; Residence permit (Iqama); Bank account (IBAN); VAT registration number; Commercial registration number (CR) |
| Senegal | 5 | Passport number; National identification number (NIN); Bank account (RIB); Company number (NINEA); Trade register number (RCCM) |
| South Africa | 7 | Passport number; Identity number; Income tax reference number; Bank account (branch code, account number); Driver licence number; VAT registration number; Company registration number (CIPC) |
| Tanzania | 4 | Passport number; National ID number (NIDA); Taxpayer identification number (TIN); VAT registration number (VRN) |
| Tunisia | 5 | Passport number; National identity card (CIN); Tax number (matricule fiscal); Bank account (IBAN); Tax number of a company (matricule fiscal) |
| Turkey | 8 | Passport number; Identity number (TC Kimlik No); Tax number (VKN); Driver licence number; Bank account (IBAN); Identity number of a foreigner (YKN); Tax number of a company (VKN); Central register number (MERSIS) |
| Uganda | 4 | Passport number; National identification number (NIN); Taxpayer identification number (TIN); Taxpayer number of a company (TIN) |
| United Arab Emirates | 6 | Passport number; Emirates ID number; Residence visa (file number); Bank account (IBAN); Tax registration number (TRN); Trade licence number |
| Zambia | 4 | Passport number; National registration card (NRC); Taxpayer number (TPIN); Taxpayer number of a company (TPIN) |
| Zimbabwe | 4 | Passport number; National ID number; Taxpayer identification number (TIN); VAT registration number |

</details>

<details>
<summary>North, Central and South America: 23 countries</summary>

| Country | Kinds | Numbers of |
| --- | --- | --- |
| Argentina | 5 | Passport number; National identity document (DNI); Tax and labour number of a person (CUIT/CUIL); Bank account (CBU); Tax number of a company (CUIT) |
| Bolivia | 3 | Passport number; Identity card (cedula de identidad); Tax number of a company (NIT) |
| Brazil | 10 | Passport number; Tax number of a person (CPF); Identity card (RG); Social security number (PIS/PASEP); Health card of the public health system (CNS, SUS); Driver's licence (CNH); Voter registration (titulo de eleitor); Bank account (IBAN); Tax number of a company (CNPJ); Registration number of a vehicle (RENAVAM) |
| Canada | 33 | Passport number; Passport number (booklets since May 2023); Social insurance number (SIN); Health card (Ontario, Nova Scotia, Prince Edward Island); Health insurance card, Quebec (RAMQ); Personal health number (British Columbia (PHN), Alberta (PHN), Manitoba (PHIN)); Health services number, Saskatchewan (HSN); Medicare card, New Brunswick; Medical care plan, Newfoundland and Labrador (MCP); Driver's licence (Ontario, Quebec, British Columbia, Alberta, Manitoba, Saskatchewan, Nova Scotia, New Brunswick, Newfoundland and Labrador, Prince Edward Island, Northwest Territories, Nunavut, Yukon); Bank account (transit, institution and account number); Work permit; Permanent resident card; Client number of the immigration office (UCI); Sales tax account of a company (GST/HST); Business number (BN); Trusted traveller number (NEXUS) |
| Chile | 3 | Passport number; National identity number (RUN/RUT); Tax number of a company (RUT) |
| Colombia | 4 | Passport number; Citizenship card (cedula de ciudadania, NUIP); Identity card for foreigners (cedula de extranjeria); Tax number of a company (NIT) |
| Costa Rica | 5 | Passport number; Identity card (cedula de identidad); Bank account (IBAN); Identity card for foreigners (DIMEX); Tax number of a company (cedula juridica) |
| Cuba | 2 | Passport number; Identity card (carne de identidad) |
| Dominican Republic | 4 | Passport number; Identity and voter card (cedula de identidad y electoral); Bank account (IBAN); Tax number of a company (RNC) |
| Ecuador | 3 | Passport number; Identity card (cedula de identidad); Tax number of a company (RUC) |
| El Salvador | 5 | Passport number; Identity document (DUI); Tax number of a person (NIT); Bank account (IBAN); Tax number of a company (NIT) |
| Guatemala | 5 | Passport number; Identity document (DPI, CUI); Tax number of a person (NIT); Bank account (IBAN); Tax number of a company (NIT) |
| Honduras | 4 | Passport number; Identity document (DNI); Bank account (IBAN); Tax number of a company (RTN) |
| Jamaica | 3 | Passport number; Taxpayer registration number (TRN); Taxpayer registration number of a company (TRN) |
| Mexico | 9 | Passport number; Population registry code (CURP); Tax number of a person (RFC); Social security number (NSS, IMSS); Key of the voter card (clave de elector); Number of the voter card (CIC); Number on the back of the voter card (OCR); Bank account (CLABE); Tax number of a company (RFC) |
| Nicaragua | 4 | Passport number; Identity card (cedula de identidad); Bank account (IBAN); Tax number of a company (RUC) |
| Panama | 3 | Passport number; Identity card (cedula de identidad personal); Tax number of a company (RUC) |
| Paraguay | 3 | Passport number; Identity card (cedula de identidad civil); Tax number of a company (RUC) |
| Peru | 5 | Passport number; National identity document (DNI); Bank account (CCI); Identity card for foreigners (carne de extranjeria); Tax number of a company (RUC) |
| Trinidad and Tobago | 3 | Passport number; National identification card; Tax number (BIR file number) |
| United States | 38 | Passport number; Passport card number; Social Security number (SSN); Member number of a health plan; Medicare number (MBI); Medical record number (MRN); Driver's license (California, Texas, Florida, New York, Pennsylvania, Illinois, Ohio, Georgia, North Carolina, Michigan, New Jersey, Virginia, Washington, Arizona, Massachusetts, Tennessee); Bank account (routing and account number); Bank routing number (ABA); Work visa or green card, receipt number of the immigration office (I-797); Alien registration number (A-number); Record of entry (I-94); Employer identification number (EIN); Number of a member of the armed forces (DoD ID); Number of a foreign student (SEVIS ID); Individual taxpayer identification number (ITIN); Adoption taxpayer identification number (ATIN); Number of a tax preparer (PTIN); National provider identifier of a doctor (NPI); Registration number for controlled medicines (DEA); National drug code of a medicine (NDC); Known traveler number (KTN); Number of a security (CUSIP) |
| Uruguay | 3 | Passport number; Identity card (cedula de identidad); Tax number of a company (RUT) |
| Venezuela | 4 | Passport number; Identity card (cedula de identidad); Bank account (20 digits); Tax number of a company (RIF) |

</details>
<!-- countries: end -->

## Good to know

- **Everybody is made up.** A number can by chance be the same as a real one, but the person beside it is always made up. Copies of
  passports and identity cards carry the word SPECIMEN. Mail addresses and web addresses end in `.example`, so nothing you send to
  them arrives. Do not call the phone numbers, and do not try the other numbers anywhere: by chance they can belong to somebody.
- **Labs only.** Do not mix the files with real ones. On a computer of your company they can set off an alarm at your own security
  team.
- **Who can open the shared folder can open the new files too.**
- **OneDrive and the like.** Does a program copy the place to a cloud? Then the new files go there too. For OneDrive the question
  before the start says so. With other programs, look yourself.
- **"Some are missing" at the end?** A security product stopped some files while they were written, here or on the file server. The
  set works without them.

## Delete a set

Press **D**. The toolbox deletes only files that it made and nobody has changed, and then the folders that are empty. Files that
somebody changed or added stay, and you see how many there are. [Put it back](GUIDE.md#put-it-back) does the same.

- **Did your product write a label into files, or encrypt them?** Then they count as changed and stay, like the list when you saved
  it in Excel. Delete the rest of the folder yourself.
- **The set is not on the page?** Only the computer on which you made it shows it. Open the toolbox there, or delete the folder
  yourself.
- **Something could not be deleted?** Mostly a program has a file or a folder open. Close it, then press **D** again.
- **The window was closed or the VM switched off while the files were made?** Then the set stands on the page as unfinished, and
  **D** deletes it.
- **The folder has another name or another place now?** Give it back its old name and place first, then press **D**. The toolbox
  deletes files only where it made them. Otherwise D only takes the set off the list, and you delete the folder yourself.
- **The server with the files is switched off, or a drive is not connected?** Then D cannot delete them now: try again when it is
  back. Is it gone for good, because the VM was deleted for example? D takes the set off the list, and nothing is deleted.
