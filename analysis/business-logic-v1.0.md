# Business Logic

> Development of a Web-based Community Hazard and Road Condition Reporting Platform using React, TypeScript, and Supabase for VSU Students and Baybay City Residents

- Allowed Platforms: Web, Android

## Project Details

- Company/Startup/Team Name: `<Team Name>`
- Project Code Name: Kalsada Watch
- Project Short Code: `kalsada-watch`
- Short Description: A web-based platform where VSU students and Baybay City residents report, verify, and view hazards and road conditions in their community.
- Long Description: Kalsada Watch is a React and TypeScript web application backed by Supabase (PostgreSQL, Auth, Storage, and Row Level Security). Authenticated community members can submit geotagged reports of hazards and road conditions (e.g., potholes, flooding, landslides, fallen trees, broken streetlights, accidents) with optional photos, and can confirm or comment on reports from others. Moderators review and resolve reports, while administrators monitor aggregated analytics and generate periodic reports for the campus and city community. Guests can view limited, non-sensitive content without logging in. The system is designed with privacy first: location data is protected, retention is limited, and individual user activity is not tracked or profiled.

## User Levels

| User Level              | Description |
| ----------------------- | ----------- |
| A. System Administrator | Maintains/overrides system/server configurations, manages user roles, and performs regular backups. |
| B. Administrator        | Manages the general settings of the system (e.g., hazard categories, service areas) and generates periodic system analytics and reports. |
| C. Moderator            | Reviews, verifies, categorizes, merges duplicate, and resolves/closes submitted reports; removes inappropriate content. |
| D. Contributor          | Registered VSU students and Baybay City residents who submit, confirm, and comment on hazard and road condition reports. |
| E. Guest                | Users who do not log in, but view limited contents on the app/web. |

## System Requirements

1. The app shall allow the users to authenticate using Google Sign-In integration.
2. The app shall allow the users to view verified hazard and road condition reports on an interactive map and list, filtered by category, status, and area.
3. The app shall allow the users to submit a hazard or road condition report with a category, description, location pin (or device location), and optional photo.
4. The app shall allow the users to confirm, flag, or comment on existing reports to help establish their accuracy and current status.
5. The app shall allow the users to subscribe to areas or categories of interest and receive notifications about new or updated reports.
6. The app shall allow the users to review, verify, merge, and resolve reports, and remove inappropriate content, based on their user level.
7. The app shall allow the users to view aggregated analytics and generate periodic reports on hazards and road conditions, and manage system settings and user roles, based on their user level.

## Required Solution Layers

1. Security and privacy by design. Data Privacy Act compliance, location protection, retention limits, no per-user trails, aggregation thresholds, and consent for any data resale.

## MVP Features and Access

> See the User Levels table for reference.

| Feature                                                        | Access      |
| -------------------------------------------------------------- | ----------- |
| 1. View hazard and road condition map/list (limited for guests) | A,B,C,D,E   |
| 2. Submit hazard/road condition report (with photo and location) | A,B,C,D     |
| 3. Confirm, flag, and comment on reports                       | A,B,C,D     |
| 4. Area/category subscriptions and notifications               | A,B,C,D     |
| 5. Verify, merge, resolve, and moderate reports                | A,B,C       |
| 6. Analytics dashboard, periodic reports, and system settings  | A,B         |
| 7. User role management, server configuration, and backups     | A           |

## Notes
- Platform: Web only for this project (Android is allowed by the template but out of scope); the UI should be responsive for mobile browsers.
- Tech stack: React + TypeScript (frontend); Supabase for PostgreSQL, Auth (Google provider), Storage (photos), and Row Level Security enforcing the access levels above.
- Guests see limited content only: verified reports with generalized (coarse) locations and no photos, comments, or contributor information.
- Reports show contributor identity only to Moderators and above; public views are anonymous.
- Analytics are shown only in aggregate, with a minimum threshold per area/category before figures are displayed.
- Report photos and precise coordinates are subject to a defined retention limit and are removed or generalized after a report is resolved.
- Team name is left as a placeholder; the project code name and short code are suggestions and can be renamed.
# Business Logic

> Development of a/an `<Platform>` `<App/Software Type>` using `<Tech Stack>` for `<Userbase>`

- Allowed Platforms: Web, Android

## Project Details

- Company/Startup/Team Name: `<Team Name>`
- Project Code Name: `<Code Name>`
- Project Short Code: `<short-code>`
- Short Description: `<project-description>`
- Long Description: `<long-description>`

## User Levels

> Note: Modify/rename the list of users based on the actual users that you expect to use the system.

|       User Level        |                                         Description                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| A. System Administrator | Maintains/overrides system/server configurations and performs regular backups.                    |
| B. Administrator        | Manages the general settings of the system and generates periodic system analytics and reports.   |
| C. Moderator            |                                                                                                   |
| D. Contributor          |                                                                                                   |
| E. Guest                | Users who do not log in, but view limited contents on the app/web.                                |

## System Requirements

1. The app shall allow the users to authenticate using Google Sign-In integration.
2. The app shall allow the users to ...
3. The app shall allow the users to ...
4. The app shall allow the users to ...
5. The app shall allow the users to ...
6. The app shall allow the users to ...
7. The app shall allow the users to ...

## Required Solution Layers

1. Security and privacy by design. Data Privacy Act compliance, location protection, retention limits, no per-user trails, aggregation thresholds, and consent for any data resale.

## MVP Features and Access

> See the User Levels table for reference.

| Feature                                                                           | Access      |
| --------------------------------------------------------------------------------- | ----------- |
| 1.View hazard and road condition map/list (limited for guests)                    | A,B,C,D,E   |
| 2.Submit hazard/road condition report (with photo and location)                   | A,B,C,D     |
| 3.Confirm, flag, and comment on reports                                           | A,B,C,D     |
| 4.Area/category subscriptions and notifications                                   | A,B,C,D     |
| 5.Verify, merge, resolve, and moderate reports                                    | A,B,C       |
| 6.Analytics dashboard, periodic reports, and system settings                      | A,B         |
| 7.User role management, server configuration, and backups                         | A           |

## Notes
- xxx
