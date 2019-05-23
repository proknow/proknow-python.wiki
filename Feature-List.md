- [Identity and Access Management](#identity-and-access-management)
  - [Workspaces](#workspaces)
  - [Roles](#roles)
  - [Users](#users)
- [Organization Settings](#organization-settings)
  - [Organization Custom Metrics](#organization-custom-metrics)
  - [Organization Scorecard Templates](#organization-scorecard-templates)
  - [Organization Objective Templates](#organization-objective-templates)
  - [Organization Renaming Rules](#organization-renaming-rules)
  - [Organization Workflows](#organization-workflows)
  - [Organization Checklist Templates](#organization-checklist-templates)
- [Collections](#collections)
  - [Core](#core)
  - [Collection Patients](#collection-patients)
  - [Collection ROIs](#collection-rois)
  - [Collection Computed Metrics](#collection-computed-metrics)
  - [Collection Custom Metrics](#collection-custom-metrics)
  - [Collection Bookmarks](#collection-bookmarks)
  - [Collection Scorecards](#collection-scorecards)
- [Patients](#patients)
  - [Core](#core-1)
  - [Patient Checklists](#patient-checklists)
  - [Patient Checklist Items](#patient-checklist-items)
  - [Patient Notes](#patient-notes)
  - [Patient Documents](#patient-documents)
  - [Patient Copies](#patient-copies)
  - [Studies](#studies)
- [Uploads](#uploads)
- [Entities](#entities)
  - [Core](#core-2)
  - [Entity Scorecards](#entity-scorecards)
  - [Image Sets](#image-sets)
  - [Structure Sets](#structure-sets)
  - [Structure Set Drafts](#structure-set-drafts)
  - [Structure Set Versions](#structure-set-versions)
  - [Plans](#plans)
  - [Doses](#doses)
  - [Dose Metrics](#dose-metrics)

# Identity and Access Management

## Workspaces

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>POST&nbsp;/workspaces</code></td>
      <td>Create a workspace.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:id</code></td>
      <td>Delete a workspace.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces</code></td>
      <td>Query workspaces.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:id</code></td>
      <td>Update a workspace.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
  </tbody>
</table>

## Roles

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>POST&nbsp;/roles</code></td>
      <td>Create a role.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/roles/:id</code></td>
      <td>Delete a role.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/roles/:id</code></td>
      <td>Get a role.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/roles</code></td>
      <td>Query roles.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/roles/:id</code></td>
      <td>Update a role.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
  </tbody>
</table>

## Users

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>POST&nbsp;/users</code></td>
      <td>Create a user.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/users/:id</code></td>
      <td>Delete a user.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/users/:id</code></td>
      <td>Get a user.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/users</code></td>
      <td>Query users.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/users/:id</code></td>
      <td>Update a user.</td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
  </tbody>
</table>

# Organization Settings

## Organization Custom Metrics

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/metrics/custom</code></td>
      <td>Create a custom metric.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/metrics/custom</code></td>
      <td>Query custom metrics.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/metrics/custom/:id</code></td>
      <td>Get a custom metric.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/metrics/custom/:id</code></td>
      <td>Delete a custom metric.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/metrics/custom/:id</code></td>
      <td>Updates a custom metric.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
  </tbody>
</table>

## Organization Scorecard Templates

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/metrics/templates</code></td>
      <td>Create an organization scorecard template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/metrics/templates</code></td>
      <td>Query organization scorecard templates.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/metrics/templates/:msid</code></td>
      <td>Get an organization scorecard template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/metrics/templates/:msid</code></td>
      <td>Delete an organization scorecard template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/metrics/templates/:msid</code></td>
      <td>Updates an organization scorecard template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Objective Templates

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/metrics/objectives</code></td>
      <td>Create an organization metric objective.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/metrics/objectives</code></td>
      <td>Query organization metric objectives.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/metrics/objectives/:id</code></td>
      <td>Delete an organization metric objectives.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Renaming Rules

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/renaming/search</code></td>
      <td>Perform a renaming rule search.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/renaming/rules</code></td>
      <td>Query renaming rules.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/renaming/rules</code></td>
      <td>Update renaming rules.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/renaming/rules/:id/exec</code></td>
      <td>Execute a renaming rule.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Workflows

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/checklists/workflows</code></td>
      <td>Create an organization workflow.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/checklists/workflows</code></td>
      <td>Query organization workflows.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/checklists/workflows/:id</code></td>
      <td>Update an organization workflow.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/checklists/workflows/:id</code></td>
      <td>Delete an organization workflow.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/checklists/workflows/:id/patients/checklists</code></td>
      <td>Query patient checklists within a workflow.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Checklist Templates

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/checklists/templates</code></td>
      <td>Create an organization checklist template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/checklists/templates</code></td>
      <td>Query organization checklist templates.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/checklists/templates/:id</code></td>
      <td>Update an organization checklist template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/checklists/templates/:id</code></td>
      <td>Delete an organization checklist template.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

# Collections

## Core

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/collections</code></td>
      <td>Create a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections</code></td>
      <td>Query collections.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id</code></td>
      <td>Get a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/collections/:id</code></td>
      <td>Delete a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/collections/:id</code></td>
      <td>Update a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>PATCH&nbsp;/collections/:id/workspaces</code></td>
      <td>Update workspaces for a collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/analysis/:tag</code></td>
      <td>Get analysis data for a collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Patients

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/collections/:id/patients</code></td>
      <td>Query patients for a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/collections/:id/workspaces/:wid/patients</code></td>
      <td>Delete patients from a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/collections/:id/workspaces/:wid/patients</code></td>
      <td>Add patients to a collection.</td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
  </tbody>
</table>

## Collection ROIs

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/collections/:id/rois</code></td>
      <td>Query ROIs observed in collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/rois/patients</code></td>
      <td>Query patients in collection with specified ROI.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Computed Metrics

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/collections/:id/metrics/computed</code></td>
      <td>Query computed metrics across collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/metrics/computed/values</code></td>
      <td>Query computed metric values across collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/collections/:id/metrics/computed</code></td>
      <td>Adds computed metrics across collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/collections/:id/metrics/computed</code></td>
      <td>Removes computed metrics across collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Custom Metrics

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/collections/:id/metrics/custom</code></td>
      <td>Query custom metrics across collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/metrics/custom/values</code></td>
      <td>Query custom metric values across collection.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Bookmarks

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/collections/:id/bookmarks</code></td>
      <td>Create a collection bookmark.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/bookmarks</code></td>
      <td>Query collection bookmarks.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/collections/:id/bookmarks/:bid</code></td>
      <td>Delete a collection bookmark.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/collections/:id/bookmarks/:bid</code></td>
      <td>Update a collection bookmark.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Scorecards

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/collections/:id/metrics/sets</code></td>
      <td>Create a collection scorecard.</td>
      <td>:alarm_clock: In Progress (v0.7.0)</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/metrics/sets/:msid</code></td>
      <td>Get a collection scorecard.</td>
      <td>:alarm_clock: In Progress (v0.7.0)</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/collections/:id/metrics/sets</code></td>
      <td>Query collection scorecards.</td>
      <td>:alarm_clock: In Progress (v0.7.0)</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/collections/:id/metrics/sets/:msid</code></td>
      <td>Delete a collection scorecard.</td>
      <td>:alarm_clock: In Progress (v0.7.0)</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/collections/:id/metrics/sets/:msid</code></td>
      <td>Update a collection scorecard.</td>
      <td>:alarm_clock: In Progress (v0.7.0)</td>
    </tr>
  </tbody>
</table>

# Patients

## Core

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients</code></td>
      <td>Create a patient.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients</code></td>
      <td>Query patients.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id</code></td>
      <td>Get a patient.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/patients/:id</code></td>
      <td>Delete a patient.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/patients/:id</code></td>
      <td>Update a patient.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>PATCH&nbsp;/workspaces/:wid/patients/metadata</code></td>
      <td>Update patient metadata.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id/state</code></td>
      <td>Get patient state.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/lookup</code></td>
      <td>Lookup patients.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>PATCH&nbsp;/workspaces/:wid/patients/:id/collections</code></td>
      <td>Update patient collections.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:id/move</code></td>
      <td>Move a patient.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Checklists

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:id/checklists</code></td>
      <td>Create a checklist for a patient.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id/checklists</code></td>
      <td>Query checklists for a patient.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id/checklists/:cid</code></td>
      <td>Get a checklist for a patient.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/patients/:id/checklists/:cid</code></td>
      <td>Delete a checklist for a patient.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/patients/:id/checklists/:cid/state/:sid</code></td>
      <td>Update the checklist state for a patient.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Checklist Items

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items</code></td>
      <td>Add an item to a patient checklist.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/:id</code></td>
      <td>Update a patient checklist item.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/update</code></td>
      <td>Update patient checklist items in a batch.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/order</code></td>
      <td>Order patient checklist items.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/delete</code></td>
      <td>Delete patient checklist items.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Notes

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:id/notes</code></td>
      <td>Create a patient note.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id/notes</code></td>
      <td>Query patient notes.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/patients/:id/notes/:nid</code></td>
      <td>Update a patient note.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/patients/:id/notes/:nid</code></td>
      <td>Delete a patient note.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Documents

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/:id/documents/:name</code></td>
      <td>Create a patient document.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id/documents/:did/:name</code></td>
      <td>Stream a patient document.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/patients/:id/documents</code></td>
      <td>Query patient documents.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/patients/:id/documents/:did</code></td>
      <td>Update a patient document.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/patients/:id/documents/:did</code></td>
      <td>Delete a patient document.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Copies

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/patients/copies</code></td>
      <td>Create a patient copy operation.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/patients/copies/:id</code></td>
      <td>Gets the result of a patient copy operation.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Studies

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/studies/:id</code></td>
      <td>Update a study.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

# Uploads

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/uploads</code></td>
      <td>Create an upload.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/uploads</code></td>
      <td>Query uploads.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/uploads</code></td>
      <td>Delete uploads.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/uploads/:id</code></td>
      <td>Delete an upload.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/uploads/resolve</code></td>
      <td>Resolve conflicts in patient uploads.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/uploads/chunks</code></td>
      <td>Gets information about an upload chunk.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/uploads/chunks</code></td>
      <td>Post an upload chunk.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
  </tbody>
</table>

# Entities

## Core

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/entities/:id</code></td>
      <td>Update an entity.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/entities/:id/parent/:pid</code></td>
      <td>Update an entity parent.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/entities/:id</code></td>
      <td>Delete an entity.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PATCH&nbsp;/workspaces/:wid/entities</code></td>
      <td>Update a batch of patients.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Entity Scorecards

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/entities/:id/metrics/sets</code></td>
      <td>Create an entity scorecard.</td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/entities/:id/metrics/sets</code></td>
      <td>Query entity scorecards.</td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/entities/:id/metrics/sets/:msid</code></td>
      <td>Get an entity scorecard.</td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/entities/:id/metrics/sets/:msid</code></td>
      <td>Delete an entity scorecard.</td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/entities/:id/metrics/sets/:msid</code></td>
      <td>Update an entity scorecard.</td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
  </tbody>
</table>

## Image Sets

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/imagesets/:id</code></td>
      <td>Get an image entity.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/imagesets/:id/images/:iid/dicom</code></td>
      <td>Stream a DICOM image.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/imagesets/:id/images/:tag</code></td>
      <td>Stream data for a DICOM image.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Structure Sets

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/structuresets</code></td>
      <td>Create a structure set.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/structuresets/:id</code></td>
      <td>Get a structure set.</td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/structuresets/:id/rois/:tag</code></td>
      <td>Stream data for an ROI.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Structure Set Drafts

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft</code></td>
      <td>Create a structure set draft.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/structuresets/:id/draft/lock</code></td>
      <td>Get a structure set draft lock.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/structuresets/:id/draft/lock/:lid</code></td>
      <td>Renew a structure set draft lock.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/structuresets/:id/draft/lock/:lid</code></td>
      <td>Release a structure set draft lock.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft/rois</code></td>
      <td>Create a new draft ROI.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/structuresets/:id/draft/rois/:rid</code></td>
      <td>Update a draft ROI.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/structuresets/:id/draft/rois/:rid/data</code></td>
      <td>Update data for a draft ROI.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/structuresets/:id/draft/rois/:rid</code></td>
      <td>Remove a draft ROI.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft/approve</code></td>
      <td>Approve a structure set draft.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft/discard</code></td>
      <td>Discard a structure set draft.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
  </tbody>
</table>

## Structure Set Versions

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/structuresets/:id/versions</code></td>
      <td>Query structure set versions.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid/status</code></td>
      <td>Get the status of a structure set version.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid/dicom</code></td>
      <td>Stream structure set version DICOM file.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid</code></td>
      <td>Update a structure set version.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>DELETE&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid</code></td>
      <td>Delete a structure set version.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td><code>POST&nbsp;/workspaces/:wid/structuresets/:id/approve/:vid</code></td>
      <td>Revert to a structure set version.</td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
  </tbody>
</table>

## Plans

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/plans/:id</code></td>
      <td>Get a plan entity.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/plans/:id/dicom</code></td>
      <td>Stream a DICOM plan.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/plans/:id/delivery/:tag</code></td>
      <td>Get delivery information for a plan.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Doses

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/doses/:id</code></td>
      <td>Get a dose entity.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/doses/:id/dicom</code></td>
      <td>Stream a DICOM dose.</td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/doses/:id/analysis/:tag</code></td>
      <td>Get analysis information for a dose.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>GET&nbsp;/doses/:id/slices/:tag</code></td>
      <td>Get slice data for a dose.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Dose Metrics

<table>
  <thead>
    <tr>
      <th>Route</th>
      <th>Description</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td><code>GET&nbsp;/workspaces/:wid/doses/:id/metrics</code></td>
      <td>Query metrics for a dose.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td><code>PUT&nbsp;/workspaces/:wid/doses/:id/metrics</code></td>
      <td>Update metrics for a dose.</td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>
