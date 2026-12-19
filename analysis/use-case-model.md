# Use Case Model

TITLE: Development of a Web-based Community Hazard and Road Condition Reporting Platform using React, TypeScript, and Supabase for VSU Students and Baybay City Residents
TEAM: Ctrl Alt Delight

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users
    a. Authenticate with Google
    b. Sign out
    c. Show authentication error
B. Manage accounts and roles
C. Browse reports
    d. Display reports
    e. Filter reports
D. Submit reports
    f. Select a category
    g. Set a report location
    h. Attach an optional photo
    i. Use device location
    j. Remove photo metadata
E. Confirm or flag reports
F. Moderate reports
    k. Check moderator permissions
    l. Record review outcome
    m. Link duplicate reports
    n. Hide or remove content
G. View report details and history
    o. Display report details
    p. View status history
H. Protect report data
    q. Enforce role permissions
    r. Generalize public locations
    s. Restrict photo access
    t. Prevent profiling and commercial reuse
I. View safety guidance

## Actors
1. Guest
2. Contributor
3. Moderator
4. Administrator
5. Platform Administrator
6. Google Sign-In
7. Supabase
8. Device Location Service

## Generalizations

## Communications
1 -> {C, G, I}
2 -> {A, C, D, E, G, I}
3 -> {A, C, D, E, F, G, I}
A <- {6, 7}
B <- {4, 5, 7}
C <- {4, 5, 7}
D <- {4, 7}
E <- {4, 7}
F <- {4, 7}
G <- {4, 5, 7}
H <- 7
I <- {4, 5}
i <- 8

## Relationships
A -> a
b <- A
c <- A
B -> H
C -> {d, H}
e <- C
D -> {f, g, H}
h <- D
i <- g
h -> j
E -> H
F -> {k, l, H}
m <- F
n <- F
G -> {o, H}
p <- G
H -> {q, t}
r <- H
s <- H

## Specifications
A:
- pre-condition: The user can access the authentication controls.
- post-condition: The user is signed in or has ended the session as requested.
- exception: If Google Sign-In or Supabase rejects the request, then show an authentication error on the sign-in page.
B:
- pre-condition: An account or role change is requested through restricted administration outside the public interface.
- post-condition: Authorized account and role changes are applied, and platform administrators maintain project configuration and backups.
- exception: If the user is not authorized, then show an access denial on the restricted administration page.
C:
- pre-condition: The user opens public report browsing.
- post-condition: The user can view public reports on a map or in a list and filter them.
- exception: If report retrieval fails, then show a load error on the report browser.
D:
- pre-condition: The user is signed in with permission to submit a report.
- post-condition: The report is saved with its required category, location, and description and is marked new and unreviewed.
- exception: If a required field is missing, then show validation feedback on the submission form.
E:
- pre-condition: The user is signed in and can access the report.
- post-condition: The app records the user's still-present confirmation or flag as community input.
- exception: If the user cannot access the report, then show an access error on the report view.
F:
- pre-condition: The user has moderator or administrator permissions and a report is available for review.
- post-condition: The report outcome and status change are recorded in its history.
- exception: If the user lacks moderation permission, then show an access denial on the moderation queue.
G:
- pre-condition: The user selects a report they are allowed to view.
- post-condition: The user sees the permitted report details, status, recency, and status history.
- exception: If the report is unavailable to the user, then show an unavailable notice on the report view.
H:
- pre-condition: A user or use case requests report or account data.
- post-condition: Only role-authorized data is returned, and public views use approximate locations without private details or photos.
- exception: If a request is unauthorized, then deny it and show an access error on the requested view before returning restricted data.
I:
- pre-condition: The user opens the app or report browser.
- post-condition: The user is informed that the app is not an official source or emergency service and is directed to local emergency channels for immediate assistance.
- exception: If the safety notice cannot be displayed, then show a notice availability error on the current page.

## Basic flow
A:
1. The guest opens the sign-in page. -> The authentication controls appear.
2. The guest selects sign up or sign in with Google. -> The app starts Google Sign-In through Supabase.
3. The guest selects a Google account. -> Google Sign-In returns an authentication result.
4. The app processes the result through Supabase. -> The user is signed in or signed up.
5. The signed-in user selects sign out. -> Supabase ends the session.
B:
1. The administrator opens the restricted account-management process. -> Account and role management is available to authorized administrators.
2. The administrator selects an account or role change. -> The process applies the authorized change.
3. The platform administrator maintains project configuration and backups. -> Supabase reflects the platform maintenance action.
C:
1. The guest opens public report browsing. -> The app requests reports for VSU and Baybay City from Supabase.
2. The guest selects the map or list view. -> The app displays public reports with approximate locations.
3. The guest selects category, status, or recency filters. -> The app displays matching reports.
D:
1. The contributor starts a report. -> The app presents the required fields, optional photo field, and fixed categories for road damage, flooding, landslide, fallen tree or debris, damaged streetlight, and other hazard.
2. The contributor selects a fixed category. -> The app records the category.
3. The contributor places a map pin or grants permission to use device location. -> The app records the report location.
4. The contributor enters a short description and may attach a photo. -> The app explains the data request and removes photo metadata before storage.
5. The contributor submits the report. -> The app saves it as new and unreviewed.
E:
1. The contributor opens a report. -> The app displays its current status.
2. The contributor marks it as still present or flags it for review. -> The app records community input or creates a moderation flag.
F:
1. The moderator opens the moderation queue. -> The app displays reports for review.
2. The moderator selects a report. -> The app displays permitted report details and status history.
3. The moderator reviews the report and chooses an outcome. -> {"The report is marked moderator-reviewed.", "The report is resolved.", "The duplicate links to the active report.", "The inappropriate or misleading content is hidden or removed."}
4. The moderator completes the review. -> The app records the status change in the report history.
G:
1. The user selects a report. -> The app displays its submission time, latest status-update time, category, description, and approximate public location, labels new reports unreviewed, and distinguishes community-confirmed, moderator-reviewed, resolved, duplicate, and hidden statuses for authorized users without implying official verification.
2. The user follows the active-report link on a duplicate report. -> The app directs the user to the linked active report.
3. The user views the report history. -> The app displays recorded status changes.
H:
1. The user requests report or account data. -> Supabase applies role-based access and storage policies.
2. The guest requests public report details. -> The app returns limited details and approximate locations without contributor identities, precise coordinates, or photos.
3. The report submitter or a moderator requests a photo. -> Supabase restricts access to authorized users.
4. A user uploads a photo. -> The app removes metadata before storing it.
5. The app handles personal or precise-location data. -> The app does not build individual activity profiles, expose identifying small-group aggregates, or commercially reuse the data.
I:
1. The user opens the app or report browser. -> The app displays the community-awareness, non-emergency, and non-official-source notice.
2. The user views the safety guidance. -> The app directs the user to local emergency channels for immediate assistance.
```
