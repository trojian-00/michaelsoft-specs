# Project Estimation (COSMIC)

TITLE: Development of a Web-based Community Hazard and Road Condition Reporting Platform using React, TypeScript, and Supabase for VSU Students and Baybay City Residents
TEAM: Ctrl Alt Delight

## Estimate

```
# Project Estimation (Target)
Development of a Web-based Community Hazard and Road Condition Reporting Platform using React, TypeScript, and Supabase for VSU Students and Baybay City Residents

## Data List
Data Group
Google Identity
User Accounts
Reports
Community Feedback
Status History
Report Photos

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate users,,,,
Authenticate users: Authenticate with Google,Authenticate with Google,Back-end,Guest initiates Google sign-in,Guest
Authenticate users: Sign out,Sign out,Back-end,Signed-in user selects sign out,Contributor
Authenticate users: Show authentication error,Show authentication error,Front-end (Web),Google Sign-In or Supabase rejects authentication,Google Sign-In or Supabase
Manage accounts and roles,Apply account or role change,Back-end,Administrator submits an account or role change,Administrator
Browse reports,Load public reports,Back-end,Guest opens public report browsing,Guest
Browse reports: Display reports,,,,
Browse reports: Filter reports,Apply report filters,Back-end,User selects category status or recency filters,Guest
Submit reports,Submit report,Back-end,Contributor submits a completed report,Contributor
Submit reports: Select a category,Select report category,Front-end (Web),Contributor selects a fixed category,Contributor
Submit reports: Set a report location,Set manual report location,Front-end (Web),Contributor places a map pin,Contributor
Submit reports: Attach an optional photo,Attach optional photo,Front-end (Web),Contributor selects an optional photo,Contributor
Submit reports: Use device location,Receive device location,Front-end (Web),Device Location Service returns permitted location,Device Location Service
Submit reports: Remove photo metadata,Remove photo metadata,Back-end,Contributor submits a report photo,Contributor
Confirm or flag reports,Mark report still present,Back-end,Contributor marks a report as still present,Contributor
Confirm or flag reports,Flag report for review,Back-end,Contributor flags a report,Contributor
Moderate reports,Load moderation queue,Back-end,Moderator opens the moderation queue,Moderator
Moderate reports,Select report for review,Back-end,Moderator selects a report,Moderator
Moderate reports: Check moderator permissions,,,,
Moderate reports: Record review outcome,Mark report moderator-reviewed,Back-end,Moderator marks a report moderator-reviewed,Moderator
Moderate reports: Record review outcome,Resolve report,Back-end,Moderator resolves a report,Moderator
Moderate reports: Link duplicate reports,Link duplicate to active report,Back-end,Moderator links a duplicate report,Moderator
Moderate reports: Hide or remove content,Hide or remove report,Back-end,Moderator hides or removes content,Moderator
View report details and history,,,,
View report details and history: Display report details,Display selected report details,Back-end,User selects a report,Guest
View report details and history: Display report details,Follow active-report link,Back-end,User follows a duplicate report link,Guest
View report details and history: View status history,View report status history,Back-end,User requests report history,Guest
Protect report data,,,,
Protect report data: Enforce role permissions,,,,
Protect report data: Generalize public locations,,,,
Protect report data: Restrict photo access,Retrieve authorized report photo,Back-end,Report submitter or moderator requests a photo,Contributor or Moderator
Protect report data: Prevent profiling and commercial reuse,,,,
View safety guidance,,,,

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate users: Authenticate with Google,Authenticate with Google,Entry,User Accounts
Authenticate users: Authenticate with Google,Authenticate with Google,Entry,Google Identity
Authenticate users: Authenticate with Google,Authenticate with Google,Read,User Accounts
Authenticate users: Authenticate with Google,Authenticate with Google,Write,User Accounts
Authenticate users: Authenticate with Google,Authenticate with Google,Exit,User Accounts
Authenticate users: Sign out,Sign out,Entry,User Accounts
Authenticate users: Sign out,Sign out,Write,User Accounts
Authenticate users: Sign out,Sign out,Exit,User Accounts
Authenticate users: Show authentication error,Show authentication error,Entry,User Accounts
Authenticate users: Show authentication error,Show authentication error,Exit,User Accounts
Manage accounts and roles,Apply account or role change,Entry,User Accounts
Manage accounts and roles,Apply account or role change,Read,User Accounts
Manage accounts and roles,Apply account or role change,Write,User Accounts
Manage accounts and roles,Apply account or role change,Exit,User Accounts
Browse reports,Load public reports,Entry,Reports
Browse reports,Load public reports,Read,Reports
Browse reports,Load public reports,Exit,Reports
Browse reports: Filter reports,Apply report filters,Entry,Reports
Browse reports: Filter reports,Apply report filters,Read,Reports
Browse reports: Filter reports,Apply report filters,Exit,Reports
Submit reports,Submit report,Entry,Reports
Submit reports,Submit report,Write,Reports
Submit reports,Submit report,Exit,Reports
Submit reports: Select a category,Select report category,Entry,Reports
Submit reports: Select a category,Select report category,Exit,Reports
Submit reports: Set a report location,Set manual report location,Entry,Reports
Submit reports: Set a report location,Set manual report location,Exit,Reports
Submit reports: Attach an optional photo,Attach optional photo,Entry,Report Photos
Submit reports: Attach an optional photo,Attach optional photo,Exit,Report Photos
Submit reports: Use device location,Receive device location,Entry,Reports
Submit reports: Use device location,Receive device location,Exit,Reports
Submit reports: Remove photo metadata,Remove photo metadata,Entry,Report Photos
Submit reports: Remove photo metadata,Remove photo metadata,Write,Report Photos
Confirm or flag reports,Mark report still present,Entry,Community Feedback
Confirm or flag reports,Mark report still present,Read,Reports
Confirm or flag reports,Mark report still present,Write,Community Feedback
Confirm or flag reports,Mark report still present,Write,Reports
Confirm or flag reports,Mark report still present,Exit,Community Feedback
Confirm or flag reports,Flag report for review,Entry,Community Feedback
Confirm or flag reports,Flag report for review,Read,Reports
Confirm or flag reports,Flag report for review,Write,Community Feedback
Confirm or flag reports,Flag report for review,Exit,Community Feedback
Moderate reports,Load moderation queue,Entry,Reports
Moderate reports,Load moderation queue,Read,Reports
Moderate reports,Load moderation queue,Exit,Reports
Moderate reports,Select report for review,Entry,Reports
Moderate reports,Select report for review,Read,Reports
Moderate reports,Select report for review,Read,Status History
Moderate reports,Select report for review,Exit,Reports
Moderate reports,Select report for review,Exit,Status History
Moderate reports: Record review outcome,Mark report moderator-reviewed,Entry,Reports
Moderate reports: Record review outcome,Mark report moderator-reviewed,Read,Reports
Moderate reports: Record review outcome,Mark report moderator-reviewed,Write,Reports
Moderate reports: Record review outcome,Mark report moderator-reviewed,Write,Status History
Moderate reports: Record review outcome,Mark report moderator-reviewed,Exit,Reports
Moderate reports: Record review outcome,Resolve report,Entry,Reports
Moderate reports: Record review outcome,Resolve report,Read,Reports
Moderate reports: Record review outcome,Resolve report,Write,Reports
Moderate reports: Record review outcome,Resolve report,Write,Status History
Moderate reports: Record review outcome,Resolve report,Exit,Reports
Moderate reports: Link duplicate reports,Link duplicate to active report,Entry,Reports
Moderate reports: Link duplicate reports,Link duplicate to active report,Read,Reports
Moderate reports: Link duplicate reports,Link duplicate to active report,Write,Reports
Moderate reports: Link duplicate reports,Link duplicate to active report,Write,Status History
Moderate reports: Link duplicate reports,Link duplicate to active report,Exit,Reports
Moderate reports: Hide or remove content,Hide or remove report,Entry,Reports
Moderate reports: Hide or remove content,Hide or remove report,Read,Reports
Moderate reports: Hide or remove content,Hide or remove report,Write,Reports
Moderate reports: Hide or remove content,Hide or remove report,Write,Status History
Moderate reports: Hide or remove content,Hide or remove report,Exit,Reports
View report details and history: Display report details,Display selected report details,Entry,Reports
View report details and history: Display report details,Display selected report details,Read,Reports
View report details and history: Display report details,Display selected report details,Exit,Reports
View report details and history: Display report details,Follow active-report link,Entry,Reports
View report details and history: Display report details,Follow active-report link,Read,Reports
View report details and history: Display report details,Follow active-report link,Exit,Reports
View report details and history: View status history,View report status history,Entry,Status History
View report details and history: View status history,View report status history,Read,Status History
View report details and history: View status history,View report status history,Exit,Status History
Protect report data: Restrict photo access,Retrieve authorized report photo,Entry,Report Photos
Protect report data: Restrict photo access,Retrieve authorized report photo,Read,Report Photos
Protect report data: Restrict photo access,Retrieve authorized report photo,Exit,Report Photos
```
