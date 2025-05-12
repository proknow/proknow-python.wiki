This page is no longer maintained. Please visit https://proknow-python.readthedocs.io/en/latest/usage.html#feature-list instead.

:x: - Not Implemented
:heavy_check_mark: - Implemented

|Description|Route|Status|
|--|--|--|
|Resolve the organization client from the current subdomain|`GET /api/organization/resolve`|:x:|
|Get the current organization details|`GET /api/organization`|:x:|
|Updates the current organization settings|`PATCH /api/organization`|:x:|
|Create a group|`POST /api/groups`|:x:|
|List groups|`GET /api/groups`|:x:|
|Update a group|`PATCH /api/groups/:gid`|:x:|
|Delete a group|`DELETE /api/groups/:gid`|:x:|
|List group members|`GET /api/groups/:gid/members`|:x:|
|Add a group member|`PUT /api/groups/:gid/members/:mid`|:x:|
|Delete a group member|`DELETE /api/groups/:gid/members/:mid`|:x:|
|Create a role|`POST /api/roles`|:heavy_check_mark:|
|List roles|`GET /api/roles`|:heavy_check_mark:|
|Get a role|`GET /api/roles/:rid`|:heavy_check_mark:|
|Update a role|`PATCH /api/roles/:rid`|:heavy_check_mark:|
|Delete a role|`DELETE /api/roles/:rid`|:heavy_check_mark:|
|List role assignments|`GET /api/resources/:rid/assignments`|:x:|
|Add a role assignment|`PUT /api/resources/:rid/assignments`|:x:|
|Delete a role assignment|`DELETE /api/resources/:rid/assignments`|:x:|
|Resolve permissions for a given resource|`GET /api/resources/:rid/permissions/session`|:x:|
|Create a user|`POST /api/users`|:heavy_check_mark:|
|Delete a user|`DELETE /api/users/:uid`|:heavy_check_mark:|
|Get a user|`GET /api/users/:uid`|:heavy_check_mark:|
|List users|`GET /api/users`|:heavy_check_mark:|
|Update a user|`PUT /api/users/:uid`|:heavy_check_mark:|
|Get the current user|`GET /api/user`|:heavy_check_mark:|
|Update the current user's MFA settings|`PUT /api/user/mfa`|:x:|
|Delete the current user's MFA settings|`DELETE /api/user/mfa`|:x:|
|Update the current user's preferences|`PATCH /api/user/preferences`|:x:|
|Get the current user's preferences|`GET /api/user/preferences`|:x:|
|Update the current user's state|`PATCH /api/user/state`|:x:|
|Get the current user's state|`GET /api/user/state`|:x:|
|Create an API keys|`POST /api/apikeys`|:x:|
|List API keys|`GET /api/apikeys`|:x:|
|Delete API keys|`DELETE /api/apikeys/:id`|:x:|
|Create a workspace|`POST /api/workspaces`|:heavy_check_mark:|
|Delete a workspace|`DELETE /api/workspaces/:wid`|:heavy_check_mark:|
|List workspaces|`GET /api/workspaces`|:heavy_check_mark:|
|Update a workspace|`PATCH /api/workspaces/:wid`|:heavy_check_mark:|
|Search audit events|`POST /api/audit/events/search`|:heavy_check_mark:|
|Create a custom metric|`POST /api/metrics/custom`|:heavy_check_mark:|
|List custom metrics|`GET /api/metrics/custom`|:heavy_check_mark:|
|Get a custom metric|`GET /api/metrics/custom/:id`|:heavy_check_mark:|
|Delete a custom metric|`DELETE /api/metrics/custom/:id`|:heavy_check_mark:|
|Update a custom metric|`PUT /api/metrics/custom/:id`|:heavy_check_mark:|
|Create a scorecard template|`POST /api/metrics/templates`|:heavy_check_mark:|
|List scorecard templates|`GET /api/metrics/templates`|:heavy_check_mark:|
|Get a scorecard template|`GET /api/metrics/templates/:msid`|:heavy_check_mark:|
|Delete a scorecard template|`DELETE /api/metrics/templates/:msid`|:heavy_check_mark:|
|Update a scorecard template|`PUT /api/metrics/templates/:msid`|:heavy_check_mark:|
|Create an organization metric objectives set|`POST /api/metrics/objectives`|:x:|
|List organization metric objectives sets|`GET /api/metrics/objectives`|:x:|
|Update an organization metric objectives set|`DELETE /api/metrics/objectives/:id`|:x|
|Perform a renaming rule search|`POST /api/renaming/search`|:heavy_check_mark:|
|List renaming rules|`GET /api/renaming/rules`|:heavy_check_mark:|
|Update renaming rules|`PUT /api/renaming/rules`|:heavy_check_mark:|
|Execute a renaming rule|`POST /api/renaming/rules/:id/exec`|:heavy_check_mark:|
|Create a checklist template|`POST /api/checklists/templates`|:x:|
|List checklist templates|`GET /api/checklists/templates`|:x:|
|Update a checklist template|`PUT /api/checklists/templates/:id`|:x:|
|Delete a checklist template|`DELETE /api/checklists/templates/:id`|:x:|
|Create a structure set template|`POST /api/structuresets/templates`|:x:|
|List structure set templates|`GET /api/structuresets/templates`|:x:|
|Update a structure set template|`PUT /api/structuresets/templates/:id`|:x:|
|Delete a structure set template|`DELETE /api/structuresets/templates/:id`|:x:|
|Create a collection|`POST /api/collections`|:heavy_check_mark:|
|List collections|`GET /api/collections`|:heavy_check_mark:|
|Get a collection|`GET /api/collections/:id`|:heavy_check_mark:|
|Delete a collection|`DELETE /api/collections/:id`|:heavy_check_mark:|
|Update a collection|`PUT /api/collections/:id`|:heavy_check_mark:|
|Update workspaces for a collection|`PATCH /api/collections/:id/workspaces`|:x:|
|Get analysis data for a collection|`GET /api/collections/:id/analysis/:tag`|:x:|
|Add patients to a collection|`PUT /api/collections/:id/workspaces/:wid/patients`|:heavy_check_mark:|
|Delete patients from a collection|`DELETE /api/collections/:id/workspaces/:wid/patients`|:heavy_check_mark:|
|List collection patients|`GET /api/collections/:id/patients`|:heavy_check_mark:|
|List ROIs observed in a collection|`GET /api/collections/:id/rois`|:x:|
|List patients in collection with specified ROI|`GET /api/collections/:id/rois/patients`|:x:|
|List analysis ROIs configured for a collection|`GET /api/collections/:id/rois/analysis`|:x:|
|Update analysis ROIs configured for a collection|`PUT /api/collections/:id/rois/analysis`|:x:|
|List collection computed metrics|`GET /api/collections/:id/metrics/computed`|:x:|
|List collection computed metric values|`GET /api/collections/:id/metrics/computed/values`|:x:|
|Add computed metrics to a collection|`PUT /api/collections/:id/metrics/computed`|:x:|
|Delete computed metrics from a collection|`DELETE /api/collections/:id/metrics/computed`|:x:|
|List collection custom metrics|`GET /api/collections/:id/metrics/custom`|:x:|
|List collection custom metric values|`GET /api/collections/:id/metrics/custom/:metric`||
|Create a bookmark for a collection|`POST /api/collections/:id/bookmarks`|:x:|
|List bookmarks for a collection|`GET /api/collections/:id/bookmarks`|:x:|
|Delete a bookmark from a collection|`DELETE /api/collections/:id/bookmarks/:aid`|:x:|
|Update a bookmark for a collection|`PUT /api/collections/:id/bookmarks/:aid`|:x:|
|Create a scorecard for a collection|`POST /api/collections/:id/metrics/sets`|:heavy_check_mark:|
|List scorecards for a collection|`GET /api/collections/:id/metrics/sets`|:heavy_check_mark:|
|Get a scorecard for a collection|`GET /api/collections/:id/metrics/sets/:msid`|:heavy_check_mark:|
|Delete a scorecard from a collection|`DELETE /api/collections/:id/metrics/sets/:msid`|:heavy_check_mark:|
|Update a scorecard for a collection|`PUT /api/collections/:id/metrics/sets/:msid`|:heavy_check_mark:|
|List prescriptions observed in a collection|`GET /api/collections/:id/prescriptions`|:x:|
|Create a patient|`POST /api/workspaces/:wid/patients`|:heavy_check_mark:|
|List patients|`GET /api/workspaces/:wid/patients`|:heavy_check_mark:|
|Get a patient|`GET /api/workspaces/:wid/patients/:id`|:heavy_check_mark:|
|Update a patient|`PUT /api/workspaces/:wid/patients/:id`|:heavy_check_mark:|
|Delete a patient|`DELETE /api/workspaces/:wid/patients/:id`|:heavy_check_mark:|
|Update metadata for a patient|`PATCH /api/workspaces/:wid/patients/metadata`|:heavy_check_mark:|
|Get patient state|`GET /api/workspaces/:wid/patients/:id/state`|:x:|
|Lookup patients|`POST /api/workspaces/:wid/patients/lookup`|:heavy_check_mark:|
|Update patient collections|`PATCH /api/workspaces/:wid/patients/:id/collections`|:x:|
|Move a patient|`POST /api/workspaces/:wid/patients/:id/move`|:x:|
|Create a scorecard for a patient|`POST /api/workspaces/:wid/patients/:id/metrics/sets`|:heavy_check_mark:|
|List scorecards for a patient|`GET /api/workspaces/:wid/patients/:id/metrics/sets`|:heavy_check_mark:|
|Get a scorecard for a patient|`GET /api/workspaces/:wid/patients/:id/metrics/sets/:msid`|:heavy_check_mark:|
|Delete a scorecard from a patient|`DELETE /api/workspaces/:wid/patients/:id/metrics/sets/:msid`|:heavy_check_mark:|
|Update a scorecard for a patient|`PUT /api/workspaces/:wid/patients/:id/metrics/sets/:msid`|:heavy_check_mark:|
|Update patient state|`POST /api/workspaces/:wid/patients/:id/state`|:x:|
|Create a checklist for a patient|`POST /api/workspaces/:wid/patients/:id/checklists`|:x:|
|List checklists for a patient|`GET /api/workspaces/:wid/patients/:id/checklists`|:x:|
|Update a checklist for a patient|`PUT /api/workspaces/:wid/patients/:id/checklists/:cid`|:x:|
|Delete a checklist from a patient|`DELETE /api/workspaces/:wid/patients/:id/checklists/:cid`|:x:|
|Create an item for a patient checklist|`POST /api/workspaces/:wid/patients/:pid/checklists/:cid/items`|:x:|
|Update an item for a patient checklist|`PUT /api/workspaces/:wid/patients/:pid/checklists/:cid/items/:id`|:x:|
|Update a batch of items for a patient checklist|`POST /api/workspaces/:wid/patients/:pid/checklists/:cid/items/update`|:x:|
|Reorder items for a patient checklist|`POST /api/workspaces/:wid/patients/:pid/checklists/:cid/items/order`|:x:|
|Delete items from a patient checklist|`POST /api/workspaces/:wid/patients/:pid/checklists/:cid/items/delete`|:x:|
|Create a note for a patient|`POST /api/workspaces/:wid/patients/:id/notes`|:x:|
|List notes for a patient|`GET /api/workspaces/:wid/patients/:id/notes`|:x:|
|Update a note for a patient|`PUT /api/workspaces/:wid/patients/:id/notes/:nid`|:x:|
|Delete a note from a patient|`DELETE /api/workspaces/:wid/patients/:id/notes/:nid`|:x:|
|Create a document for a patient|`POST /api/workspaces/:wid/patients/:id/documents/:name`|:x:|
|Download a document for a patient|`GET /api/workspaces/:wid/patients/:id/documents/:did/:name`|:x:|
|List documents for a patient|`GET /api/workspaces/:wid/patients/:id/documents`|:x:|
|Update a document for a patient|`PUT /api/workspaces/:wid/patients/:id/documents/:did`|:x:|
|Delete a document from a patient|`DELETE /api/workspaces/:wid/patients/:id/documents/:did`|:x:|
|Create a patient copy operation|`POST /api/workspaces/:wid/patients/copies`|:x:|
|Get patient copy operation details|`GET /api/patients/copies/:id`|:x:|
|Create a task for a patient|`POST /api/workspaces/:wid/patients/:id/tasks`|:heavy_check_mark:|
|List tasks for a patient|`GET /api/workspaces/:wid/patients/:id/tasks`|:heavy_check_mark:|
|Get a task for a patient|`GET /api/workspaces/:wid/patients/:id/tasks/:tid`|:heavy_check_mark:|
|Delete a task from a patient|`DELETE /api/workspaces/:wid/patients/:id/tasks/:tid`|:heavy_check_mark:|
|Update a study for a patient|`PUT /api/workspaces/:wid/studies/:id`|:heavy_check_mark:|
|Create an upload|`POST /api/workspaces/:wid/uploads`|:heavy_check_mark:|
|List uploads|`GET /api/workspaces/:wid/uploads`|:heavy_check_mark:|
|Delete matching uploads|`DELETE /api/workspaces/:wid/uploads`|:heavy_check_mark:|
|Delete an upload|`DELETE /api/workspaces/:wid/uploads/:id`|:heavy_check_mark:|
|Resolve upload conflicts|`POST /api/workspaces/:wid/uploads/resolve`|:x:|
|Get chunk information|`GET /api/uploads/chunks`|:heavy_check_mark:|
|Post an upload chunk|`POST /api/uploads/chunks`|:heavy_check_mark:|
|Create a download request|`POST /api/workspaces/:wid/downloads`|:x:|
|Create a download of audit archives|`POST /api/audit/archives`|:x:|
|Get the status of a download|`GET /api/downloads/:id/status`|:x:|
|Download a file|`GET /api/downloads/:id/:file`|:x:|
|Update an entity|`PUT /api/workspaces/:wid/entities/:id`|:heavy_check_mark:|
|Update the parent of an entity|`PUT /api/workspaces/:wid/entities/:id/parent/:pid`|:heavy_check_mark:|
|Delete an entity|`DELETE /api/workspaces/:wid/entities/:id`|:heavy_check_mark:|
|Update a batch of entities|`PATCH /api/workspaces/:wid/entities`|:heavy_check_mark:|
|Get an image set|`GET /api/workspaces/:wid/imagesets/:id`|:heavy_check_mark:|
|Get PET information for an image set|`PUT /api/workspaces/:wid/imagesets/:id/pet`|:x:|
|Download an image for an image set|`GET /api/workspaces/:wid/imagesets/:id/images/:iid/dicom`|:heavy_check_mark:|
|Create a structure set|`POST /api/workspaces/:wid/structuresets`|:heavy_check_mark:|
|Get an structure set|`GET /api/workspaces/:wid/structuresets/:id`|:heavy_check_mark:|
|Get ROI data for a structure set|`GET /api/structuresets/:id/rois/:tag`|:heavy_check_mark:|
|Create a draft for a structure set|`POST /api/workspaces/:wid/structuresets/:id/draft`|:heavy_check_mark:|
|Get a lock for a structure set draft|`GET /api/workspaces/:wid/structuresets/:id/draft/lock`|:heavy_check_mark:|
|Renew a lock for a structure set draft|`PUT /api/workspaces/:wid/structuresets/:id/draft/lock/:lid`|:heavy_check_mark:|
|Release a lock for a structure set draft|`DELETE /api/workspaces/:wid/structuresets/:id/draft/lock/:lid`|:heavy_check_mark:|
|Create an ROI for a structure set draft|`POST /api/workspaces/:wid/structuresets/:id/draft/rois`|:heavy_check_mark:|
|Update an ROI for a structure set draft|`PUT /api/workspaces/:wid/structuresets/:id/draft/rois/:rid`|:heavy_check_mark:|
|Update ROI data for a structure set draft|`PUT /api/workspaces/:wid/structuresets/:id/draft/rois/:rid/data`|:heavy_check_mark:|
|Delete an ROI from a structure set draft|`DELETE /api/workspaces/:wid/structuresets/:id/draft/rois/:rid`|:heavy_check_mark:|
|Commit the draft as new version of a structure set|`POST /api/workspaces/:wid/structuresets/:id/draft/approve`|:heavy_check_mark:|
|Discard the structure set draft|`POST /api/workspaces/:wid/structuresets/:id/draft/discard`|:heavy_check_mark:|
|List versions of a structure set|`GET /api/workspaces/:wid/structuresets/:id/versions`|:heavy_check_mark:|
|Get the status of a structure set version|`GET /api/workspaces/:wid/structuresets/:id/versions/:vid/status`|:heavy_check_mark:|
|Download the DICOM for a structure set version|`GET /api/workspaces/:wid/structuresets/:id/versions/:vid/dicom`|:heavy_check_mark:|
|Update a version of a structure set|`PUT /api/workspaces/:wid/structuresets/:id/versions/:vid`|:heavy_check_mark:|
|Delete a version from a structure set|`DELETE /api/workspaces/:wid/structuresets/:id/versions/:vid`|:heavy_check_mark:|
|Revert to a version of a structure set|`POST /api/workspaces/:wid/structuresets/:id/approve/:vid`|:heavy_check_mark:|
|Get a plan|`GET /api/workspaces/:wid/plans/:id`|:heavy_check_mark:|
|Download the DICOM for a plan|`GET /api/workspaces/:wid/plans/:id/dicom`|:heavy_check_mark:|
|Create a plan|`POST /api/workspaces/:wid/plans`|:heavy_check_mark:|
|Update the prescription information for a plan|`PUT /api/workspaces/:wid/plans/:id/prescription`|:x:|
|Update the opportunity DVH parameters for a plan|`PUT /api/workspaces/:wid/plans/:id/opportunity`|:x:|
|Get the opportunity DVH for a plan|`GET /api/plans/:id/opportunity/:tag`|:x:|
|Get a dose|`GET /api/workspaces/:wid/doses/:id`|:heavy_check_mark:|
|Download the DICOM for a dose|`GET /api/workspaces/:wid/doses/:id/dicom`|:heavy_check_mark:|
|Get the analysis data for a dose|`GET /api/doses/:id/analysis/:tag`|:heavy_check_mark:|
|Update computed metrics for a dose|`PUT /api/workspaces/:wid/doses/:id/metrics`|:heavy_check_mark:|
|Get computed metrics for a dose|`GET /api/workspaces/:wid/doses/:id/metrics`|:heavy_check_mark:|
|Create an SRO|`POST /api/workspaces/:wid/sros`|:x:|
|Get an SRO|`GET /api/workspaces/:wid/sros/:id`|:x:|
|Delete an SRO|`DELETE /api/workspaces/:wid/sros/:id`|:x:|
|Update an SRO|`PATCH /api/workspaces/:wid/sros/:id`|:x:|
|Get the status of an SRO|`GET /api/workspaces/:wid/sros/:id/status`|:x:|
|Download the DICOM for an SRO|`GET /api/workspaces/:wid/sros/:id/dicom`|:x:|