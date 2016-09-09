List of requirements copied verbatim from the original mind-map. Strike-through represents implemented requirements/those no longer applicable.

### Super Administrator
- ~~SPR-TEN-001: Able to CRUD tenancies~~
- ~~SPR-API-001: Able to enable/disable APIs / API plug-ins~~
- ~~SPR-API-002: Able to add new plug-in webservice APIs required for LP catalogue, third party integration~~
- ~~SPR-API-003: Able to remove added plug-in webservice APIs~~
- ~~SPR-QUO-005: Able to run usage reports on quote usage for tenancies~~
- ~~SPR-POL-001: Able to set and change file upload limits~~
- ~~SPR-POL-002: Able to define user creation options for tenancies~~
- ~~SPR-POL-003: Able to define system role creation options for tenancies~~

### All users
- ~~ALL-LGN-003: Able to reset my password securely~~
- ALL-PRO-001: Able to set and change my personal details
  - ~~Name~~
  - e-mail
- ~~ALL-COL-001: Able to invite collaborators to projects I own (or have sufficient permissions to)~~
- Fine grained permissions + giving users the ability to control that we consider this applies to system accounts
- ~~ALL-COL-002: Able to see all collaborators on a course/project~~
- ~~ALL-COL-003: Able to remove collaborators from a project I own (or have sufficient permissions to)~~
- ~~ALL-COL-009: Able to share guest access (for non-system users) for review on projects I own (or have sufficient permissions to)~~
- ALL-COL-011: Able to link directly to a specific component within a course

### Tenancy Admininstrator
- ~~ADM-TEN-002: Able to CRUD system roles from capabilities in the scope of a tenancy~~
- ADM-TEN-003: Able to assign/unassign tenancy-scope system roles to users within the tenancy
- ADM-TEN-005: Able to CRUD users within the tenancy
- ADM-TEN-006: Able to view system logs (users actions) within the scope of a tenancy
- ADM-TEN-007: Able to manage course/project ownership
- ~~ADM-TEN-019: Able to turn guest user access to the tenancy on/off (also applies to super admin)~~
- ADM-TEN-024: Able to set the password policy

### Content Creator

#### Look and feel
- CCR-LF-001: Able to choose a standard theme from a range of options
- CCR-LF-002: Able to choose a custom theme
- CCR-LF-003: Able to modify basic theme colour settings
- ~~CCR-LF-004: Able to modify high-level padding and spacing settings~~
- CCR-LF-005: Able to set standard font face for the course
- CCR-LF-006: Able to set the standard font size for the course
- CCR-LF-009: Able to choose background image for the entire course
- ~~CCR-LF-010: Able to choose background images for menus~~
- ~~CCR-LF-011: Able to choose background images for pages~~
- ~~CCR-LF-012: Able to choose background images for articles~~
- ~~CCR-LF-013: Able to insert a transparent placeholder which allows learners to see the background graphic **TT:** blank component??~~

#### Asset management
- ~~CCR-AMGMT-016: Able to upload themes~~
- ~~CCR-AMGMT-017: Able to change (re-upload) themes~~
- CCR-AMGMT-019: Able to delete themes

#### Navigation
- ~~CCR-MEN-001: Able to choose a generic menu from a range of options (excludes multiple standard options)~~
- ~~CCR-MEN-003: Able to upload a custom menu~~

#### Data entry / editing
- ~~CCR-WOW-001: Able to build content quickly without advanced technical expertise~~
- ~~CCR-WOW-020: Able to immediately preview my changes via providing a link on the server *on multiple devices*~~

#### Learner support
- ~~CCR-LSUP-001: Able to add/remove file resources (not in Framework 1.0 release)~~

#### Overrides
- ~~CCR-OVR-001: Able to add a ZIP archive, which will be extracted as part of the publishing process and override core Adapt code files~~
- ~~CCR-OVR-002: Able to remove the ZIP archive~~

### Developer
- ~~AUTH-DEV-001: Able to upload files to override core code (similar to: CCR-OVR-001 + 002)~~
- ~~AUTH-DEV-002: Able to test the effect of overrides in preview~~
- ~~AUTH-DEV-003: Able to turn debugging of the authoring tool on / off~~

### Guest User
- AUTH-GST-001: Able to enter the system without having to create a system account
- AUTH-GST-002: Able to view projects which are visible to guest users
- AUTH-GST-003: Able to view projects, which have been shared with the guest user's email address
- AUTH-REV-008: Able to launch content in preview mode (moved from reviewer)