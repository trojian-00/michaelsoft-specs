# Business Requirements

TITLE: Development of a Web-based Community Hazard and Road Condition Reporting Platform using React, TypeScript, and Supabase for VSU Students and Baybay City Residents
TEAM: Ctrl Alt Delight

## Requirements

```
# Requirements Determination
## User Requirements
1. The users can sign up and sign in through Google Sign-In and sign out securely, without treating sign-in as proof of residence or VSU affiliation.
2. The app will let administrators manage user accounts and their roles through a restricted process outside the public interface, while platform administrators maintain project configuration and backups.
3. The app will let guests and signed-in users browse public reports on a map and in a list and filter them by category, status, and recency within the fixed VSU and Baybay City service area through a web app responsive for mobile browsers.
4. The app will let signed-in community members submit reports with a required category, location, and short description, and an optional photo, using a manual map pin or device location only with permission.
5. The users can mark a report as still present or flag it for moderator review, and the app will label these actions as community input rather than proof of inspection.
6. The app will let moderators and administrators review reports, mark them moderator-reviewed, resolve them, link duplicates to active reports, and hide or remove inappropriate or misleading content.
7. The app will show report submission time, latest status-update time, category, description, approximate public location, and current status, labeling new reports as unreviewed and distinguishing community confirmation from moderator review without implying official validation or dispatch.
8. The app will protect contributors by keeping public locations approximate, hiding contributor identities, private account details, precise coordinates, and report photos from public views, restricting photos to their submitters and moderators, removing photo metadata, not building individual activity profiles, and not selling or commercially reusing personal or precise-location data.
9. The app will tell users it is a community awareness tool, not an emergency dispatch service or official government source, and direct users needing immediate assistance to local emergency channels.
---
-1. The app will, before launch, publish a privacy notice, define retention periods and a privacy-request process, and delete or anonymize personal and precise-location data when no longer needed, subject to applicable retention requirements, while retaining only limited operational records needed for security and moderation.
-2. The app will preserve entered report details where feasible after location denial, upload failures, or network errors and show clear success or failure feedback.
-3. Users will be able to subscribe to areas or categories and receive push or email alerts.
-4. Users will be able to post public comments, send direct messages, or maintain social profiles.
-5. The app will provide advanced analytics, scheduled report generation, data exports, and administrator-configurable categories or service areas.
-6. The app will provide a native Android application, automated hazard detection, and emergency-service integrations.
-7. The app will not automatically expire reports in the MVP; the expiry policy will be reconsidered using real usage.

## Functional Requirements
1. Authentication: The system shall allow the users to sign up, sign in through Google Sign-In, and sign out securely without treating sign-in as proof of residence or VSU affiliation.
2. User Management: The system shall allow the users to manage accounts and assign roles through restricted administration outside the public interface, while platform administrators maintain project configuration and backups.
3. Public Report Browsing: The system shall allow the users to browse public reports on a map and in a list and filter them by category, status, and recency within the fixed VSU and Baybay City service area.
4. Report Submission: The system shall allow the users to submit a report with a required category, location, and short description and an optional photo.
4. Location Selection: The system shall allow the users to place a report pin manually or share device location after granting permission and explain the purpose before requesting location or an optional photo.
4. Category Selection: The system shall allow the users to choose from the fixed categories of road damage, flooding, landslide, fallen tree or debris, damaged streetlight, and other hazard.
5. Community Feedback: The system shall allow the users to mark a report as still present or flag it for moderator review and identify these actions as community input rather than proof of inspection.
6. Moderator Review: The system shall allow the users to review reports with moderator or administrator permissions, mark them moderator-reviewed, resolve them, and hide or remove inappropriate or misleading content.
6. Duplicate Handling: The system shall allow the users to link duplicate reports to the active report when they have moderator or administrator permissions.
6. Status History: The system shall allow the users to record status changes for moderation and accountability when they have moderator or administrator permissions.
7. Report Display: The system shall allow the users to view report submission time, latest status-update time, category, description, approximate public location, and current status.
7. Status Clarity: The system shall allow the users to distinguish new, community-confirmed, moderator-reviewed, resolved, duplicate, and hidden reports without presenting community input or moderator review as official verification.
8. Privacy and Access Control: The system shall allow the users to access only report details permitted by their roles and shall enforce least-privilege permissions through Supabase Row Level Security and storage policies rather than relying only on the user interface.
8. Private Report Data: The system shall allow the users to access precise coordinates and account details only when their roles are authorized, while keeping them out of public views and restricting report photos to their submitters and moderators.
8. Photo and Data Protection: The system shall allow the users to submit optional photos after image metadata is removed and shall prevent individual activity profiling, commercial reuse of personal or precise-location data, and exposure of small-group aggregates that could identify contributors.
9. Safety Notice: The system shall allow the users to see that reports are a community awareness tool, not an emergency dispatch service or official determination, and direct users needing immediate assistance to local emergency channels.
```
