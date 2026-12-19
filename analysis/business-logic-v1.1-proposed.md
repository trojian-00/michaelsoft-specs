# Business Logic v1.1 — Proposed

> **Status:** Proposal for MVP scope and positioning
>
> A responsive web application for community-reported hazards and road conditions in VSU and Baybay City, built with React, TypeScript, and Supabase.

## Project Details

- **Company/Startup/Team Name:** `Ctrl Alt Delight`
- **Project Code Name:** Kalsada Watch
- **Project Short Code:** `KSDW`
- **Short Description:** A hyperlocal map of reported hazards and road conditions that helps VSU students and Baybay City residents see what has been reported, where it is, and whether it is still active.
- **Long Description:** Kalsada Watch gives people in the VSU and Baybay City service area one place to report and check local hazards and road conditions. Community members can submit a location, category, short description, and optional photo; other signed-in members can confirm that a report is still relevant or flag it for review. A moderator reviews reports, handles duplicates and inappropriate content, and updates their status. The map and list show report status and recency so people can distinguish new, community-confirmed, moderator-reviewed, and resolved reports. Public views use approximate locations and do not expose contributor identities. Kalsada Watch is a community awareness tool, not an emergency dispatch service or an official government source.
- **Target Users:** VSU students and personnel, Baybay City residents, and local moderators responsible for keeping public reports useful.
- **Positioning:** Unlike general-purpose social feeds, Kalsada Watch organizes local hazard reports by place, type, status, and recency. Its value is a focused, easy-to-scan community picture—not a claim that every report has been independently verified or officially acted upon.
- **Allowed Platforms:** Web only for the MVP; responsive for mobile browsers. Native Android is out of scope.

## MVP Goals and Boundaries

### Goals

1. Make it quick to find recent, relevant community reports on a map or in a list.
2. Make submitting a useful report straightforward, including when a user cannot or does not want to share device location or a photo.
3. Give moderators the minimum workflow needed to review, update, and remove reports.
4. Protect contributors by separating public report details from private account and precise-location data.

### Out of Scope for the MVP

- Area/category subscriptions, push notifications, and email alerts.
- Public comments, direct messaging, and social profiles.
- Advanced analytics, scheduled report generation, and data exports.
- User-configurable categories or service areas.
- Native Android applications, automated hazard detection, and integrations with emergency services.
- Commercial use or resale of personal or precise-location data.

These features may be considered after the core report-to-moderation workflow is in use and its needs are understood.

## User Levels

| User Level | Description | MVP Scope |
| --- | --- | --- |
| A. Platform Administrator | Maintains Supabase/project configuration, access, and backups. | Platform operations only; not a separate in-app feature set. |
| B. Administrator | Oversees moderators and the service’s operation. | Uses the same report-management tools as a Moderator; role assignment is controlled outside the public interface. |
| C. Moderator | Reviews reports, updates statuses, handles duplicates, and removes inappropriate content. | In-app moderation queue and report actions. |
| D. Contributor | Signed-in community member who submits and corroborates reports or flags content. | Core reporting and feedback features. |
| E. Guest | Any visitor who has not signed in. | Read-only access to the public map/list and limited report details. |

The MVP uses Google Sign-In for contributor and moderator access. Do not imply that Google Sign-In verifies a person’s residence or VSU affiliation. Publicly displayed contributor identity is not required.

## System Requirements

1. The app shall let guests browse public reports on a map and in a list, with filters for category, status, and recency.
2. The app shall let signed-in contributors submit a report with a required category, location, and short description, and an optional photo. Users may place a pin manually or choose to share device location; device location is not required.
3. The app shall show each report’s submission time, current status, category, description, and approximate public location. New reports may appear before moderator review but must be clearly labeled as unreviewed. Public views shall not show contributor identity, private account details, precise submitted coordinates, or photos.
4. The app shall let signed-in contributors mark a report as still present or flag it for moderator review. These actions are community input, not proof of an official inspection.
5. The app shall provide moderators with a queue to review reports, mark them as moderator-reviewed, resolve them, mark duplicates, or hide/remove inappropriate or misleading content. Status changes shall be visible in the report’s history.
6. The app shall distinguish community confirmation from moderator review. A report’s status shall not imply that a hazard has been officially validated or that a response has been dispatched.
7. The app shall enforce role-based permissions and public-location restrictions in Supabase Row Level Security and storage access policies, not only in the user interface.

## Report Lifecycle and Display

- **New:** Submitted and awaiting moderator review.
- **Community-confirmed:** One or more signed-in contributors have indicated that it is still present. This does not constitute moderator or official verification.
- **Moderator-reviewed:** A moderator has reviewed the report and considers it suitable to remain visible. This does not imply official agency verification.
- **Resolved:** A moderator has marked the reported condition as no longer active or otherwise no longer actionable.
- **Duplicate:** A moderator has linked the report to an existing report; the duplicate should direct users to the active report.
- **Hidden:** Not shown in public results because a moderator removed it from public view.

Show report recency and status prominently. New reports are visible with an unreviewed label. Do not label community-confirmed reports as “verified.” Keep a status-change record sufficient for moderation and accountability.

## Required Solution Layers

1. **Privacy and security by design**
   - Collect only account and report data needed to operate the service. Explain why location and optional photos are requested before submission.
   - Make manual pin placement available; ask permission before accessing device location.
   - Keep precise coordinates and contributor/account identifiers restricted to authorized roles. Use generalized locations in public views, including guest views.
   - Keep report photos private to the submitting contributor and moderators; do not expose them to guests or other contributors. Remove image metadata that could reveal precise location or device details on upload.
   - Apply least-privilege access using Supabase Auth, Row Level Security, and storage policies. Protect moderator actions and role assignment.
   - Publish a clear privacy notice, retention period, and contact/process for privacy requests before launch. Delete or anonymize personal and precise-location data when no longer needed, subject to applicable retention requirements.
   - Do not build individual activity profiles or sell personal or precise-location data. Retain only the limited operational records needed for security and moderation, with a defined retention period.
2. **Content integrity and safety**
   - Treat all submissions as unverified until reviewed; clearly distinguish community input from moderator review.
   - Provide a reporting/flagging path and moderator controls for duplicates, harmful content, and inaccurate reports.
   - State that the service is not for emergencies and direct users to local emergency channels when immediate assistance is needed.
3. **Reliability and usability**
   - Make the core map/list usable on mobile browsers and provide a list-based alternative to the map.
   - Handle location denial, failed uploads, and network errors without losing a user’s entered report details where feasible; show clear success or failure feedback.

## MVP Features and Access

| Feature | A. Platform Admin | B. Administrator | C. Moderator | D. Contributor | E. Guest |
| --- | --- | --- | --- | --- | --- |
| View public map/list and limited report details | Yes | Yes | Yes | Yes | Yes |
| Submit a report with optional photo | No | Yes | Yes | Yes | No |
| Mark a report as still present or flag it | No | Yes | Yes | Yes | No |
| Review, resolve, mark duplicate, or hide a report | No | Yes | Yes | No | No |
| Maintain platform configuration, assign moderator roles, and manage backups | Yes (outside the app) | No | No | No | No |

## MVP Completion Criteria

- A guest can browse and filter public reports without signing in and cannot access precise coordinates, contributor identity, or private photos.
- A guest can recognize that a new report has not yet been moderator-reviewed; photos remain inaccessible to guests and other contributors.
- A signed-in contributor can create a report with manual location and no photo or device-location permission, then see its status in the public map/list.
- A contributor can provide a still-present confirmation or flag a report; the interface labels this as community input.
- A moderator can review, resolve, mark as duplicate, or hide a report, and the resulting status is reflected consistently in the map/list.
- Unauthorized users cannot read restricted report data, upload or retrieve private files, or perform moderator actions by calling Supabase directly.
- The app communicates that reports are not emergency dispatches or official determinations.

## Notes

- **Technology:** React and TypeScript; Supabase PostgreSQL, Auth (Google provider), and Storage. Enforce access through Row Level Security and storage policies.
- **Service area:** VSU and Baybay City. Keep the MVP area fixed in the interface and configuration; do not build a general service-area management console.
- **Initial categories:** Use a small, fixed list covering the stated use case: road damage, flooding, landslide, fallen tree/debris, damaged streetlight, and other hazard. Moderators may classify submissions as needed; category administration is not an MVP feature.
- **Location precision:** Store the submitted location only as needed for moderation and map placement. Apply one documented generalization rule to public map/list views; do not expose precise coordinates in public APIs or client payloads.
- **Report freshness:** Display submission and latest status-update times. The MVP does not automatically expire reports; moderators can mark conditions resolved. Review this rule using real usage before introducing automated expiry.
- **Analytics:** Advanced dashboards and periodic reports are deferred. The MVP may use operational database queries for basic service monitoring, but shall not expose small-group aggregates that could identify contributors.
- **Project/team name:** `Ctrl Alt Delight` remains a placeholder. Kalsada Watch and `kalsada-watch` are proposed names and may be changed.
