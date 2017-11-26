This project was initially seen as a way to help SAR leadership keep track of volunteer hours from all events (meetings, trainings, searches, etc), and to make all sign-in tasks more efficient.

## Initial ideas:
- volunteer hours need to be tracked and reported - entering information from sign-in sheets to a central database can be slow, tedious, and error-prone
- the actual sign-in and sign-out process at the event takes time and could be automated
- consider bar-codes or magnetic stripes or such on SAR ID cards

## Here are the elements of the sign-in project thru early 2017:
- master hours spreadsheet
  - done in Excel because there is a fair amount of code behind it, which Google Docs cannot handle
  - this makes it harder to share - we got a Microsoft Office 365 E2 (free nonprofit) account to share the doc but have not used it much
  - ability to import sign-in spreadsheets from individual events
- event sign-in spreadsheet
  - also in Excel
  - made to work in the offline Excel app
  - uses 'iterative calculation'
  - contains the latest roster as a sheet of the spreadsheet, to allow SAR# lookup during sign-in
  - all testing was done with a proctor who asks SAR# from each entering and exiting attendee, enters it in a smartphone running the Excel app, and verifies the name; attendees without a SAR# are asked to sign in/out on paper - this was quick and effective
  - user interface
    - enter SAR# when someone signs in: their name pops up as confirmation, and they are then signed-in with a timestamp
    - enter SAR# again to sign them out - sign-out timestamp also determines total hours that volunteer spent at the event
    - can also enter a name, for attendees without SAR#s
    - did some trials with small barcode scanning (see the XSCANPET app) but did not get far - just typing a SAR# was quick enough at this stage of development

_**    WARNING: offline editing is essential if we are to use this at searches or trainings; it's not clear if the Excel app will always allow offline editing without the need to sign-in online, so, it is probably not the best long-term solution!**_

## Deficiencies in the early 2017 version (roughly in order of priority):
1. need a better way to incorporate and sync frequent roster changes (both for hours database and for sign-in tool)
2. need a better user interface for the sign-in tool that does not require a proctor - should be usable by any SAR volunteer
3. need to find a permanent offline solution (Excel app offline capability roadmap is unclear and is out of our hands)
4. need a better way to update and sync/share the master hours database

_Note: consider forward-compatibility with the T-card project when moving forward with this project!_