- [MVP requirements](#mvp-requirements)
- [Kineo MVP](#kineo-mvp)

# MVP requirements

## User management

### Own account
- Able to set and change my email

### System users
- Able to CRUD users within the tenancy
- Able to set the password policy
- Able to hold multiple roles across multiple tenancies
- Able to set the account expiry policy

## Workflow/ project management
- Able to set permissions on projects I own or have access to
- Able to lock a course (i.e. allow/prevent pro-active access for non-collaborators)
- Able to show/hide a course
- Able to manage course/project ownership
- Able to view system logs (user actions) within the scope of a tenancy
- Able to CRUD categories
- Able to use wizards to help guide me through the system
- Able to get an overview of activity and tasks on courses/projects I work on

## Plugin management
- Able to change (re-upload) framework plugins **TT: needs better error handling**
- Able to delete framework plugins
- Able to enable/disable plug-ins

## Asset management
- Able to delete assets
- Able to update assets (i.e. files specifically)
- Able to resize images (ties in with 013 and 014)
- Able to crop images
- Able to compress images

## Course authoring
- Able to have context sensitive help available throughout the system **TT:** partly -- have input-field-specific help
- Able to turn debugging of the authoring tool on / off **TT: can enable sourcemapping**
- Able to link directly to a specific component within a course
- Able to run a system validation over my course/project content files and see a log of any system readable errors (e.g. JSON checker)
- Able to see a technical log of course actions in preview mode (including tracking)
- Able to move an article across pages
- Able to see only the necessary data entry fields by default
- Able to lock a content item to prevent further changes (audit / page level locking)
- Able to configure the selected menu
- Able to transfer courses between authoring tool instances
- 'Live' preview
- Multi-device preview (e.g. wordpress)
- Preview error handling (i.e. displaying messages in browser)

### Theming
- Able to modify basic theme colour settings
- Able to set standard font face for the course
- Able to set the standard font size for the course

## Architecture
- Better support for server plugins
  * less separation between back/front-end.
- Rewrite form renderer
  * Better validation
  * More control over rendering (order, excludes, which pages options appear on)
  * More logical grouping of form elements
- General sorting out, removal of redundancy

# Kineo MVP