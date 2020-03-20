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
  - [Patient Tasks](#patient-tasks)
  - [Patient Checklists](#patient-checklists)
  - [Patient Checklist Items](#patient-checklist-items)
  - [Patient Notes](#patient-notes)
  - [Patient Documents](#patient-documents)
  - [Patient Copies](#patient-copies)
  - [Studies](#studies)
- [Uploads](#uploads)
- [SROs](#sros)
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
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Create a workspace.<br>
        <code>POST&nbsp;/workspaces</code>
      </td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Delete a workspace.<br>
        <code>DELETE&nbsp;/workspaces/:id</code>
      </td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Query workspaces.<br>
        <code>GET&nbsp;/workspaces</code>
      </td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Update a workspace.<br>
        <code>PUT&nbsp;/workspaces/:id</code>
      </td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
  </tbody>
</table>

## Roles

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Create a role.<br>
        <code>POST&nbsp;/roles</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Delete a role.<br>
        <code>DELETE&nbsp;/roles/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Get a role.<br>
        <code>GET&nbsp;/roles/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Query roles.<br><code>GET&nbsp;/roles</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Update a role.<br>
        <code>PUT&nbsp;/roles/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
  </tbody>
</table>

## Users

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Create a user.<br><code>POST&nbsp;/users</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Delete a user.<br>
        <code>DELETE&nbsp;/users/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Get a user.<br><code>GET&nbsp;/users/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Query users.<br><code>GET&nbsp;/users</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Update a user.<br>
        <code>PUT&nbsp;/users/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.1.0</td>
    </tr>
    <tr>
      <td>Gets the current user's session.<br>
        <code>GET&nbsp;/user</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
  </tbody>
</table>

# Organization Settings

## Organization Custom Metrics

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a custom metric.<br>
        <code>POST&nbsp;/metrics/custom</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Query custom metrics.<br>
        <code>GET&nbsp;/metrics/custom</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Get a custom metric.<br>
        <code>GET&nbsp;/metrics/custom/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Delete a custom metric.<br>
        <code>DELETE&nbsp;/metrics/custom/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Updates a custom metric.<br>
        <code>PUT&nbsp;/metrics/custom/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
  </tbody>
</table>

## Organization Scorecard Templates

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an organization scorecard template.<br>
        <code>POST&nbsp;/metrics/templates</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
    <tr>
      <td>Query organization scorecard templates.<br>
        <code>GET&nbsp;/metrics/templates</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
    <tr>
      <td>Get an organization scorecard template.<br>
        <code>GET&nbsp;/metrics/templates/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
    <tr>
      <td>Delete an organization scorecard template.<br>
        <code>DELETE&nbsp;/metrics/templates/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
    <tr>
      <td>Updates an organization scorecard template.<br>
        <code>PUT&nbsp;/metrics/templates/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
  </tbody>
</table>

## Organization Objective Templates

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an organization metric objective.<br>
        <code>POST&nbsp;/metrics/objectives</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query organization metric objectives.<br>
        <code>GET&nbsp;/metrics/objectives</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete an organization metric objectives.<br>
        <code>DELETE&nbsp;/metrics/objectives/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Renaming Rules

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Perform a renaming rule search.<br>
        <code>POST&nbsp;/renaming/search</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query renaming rules.<br>
        <code>GET&nbsp;/renaming/rules</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update renaming rules.<br>
        <code>PUT&nbsp;/renaming/rules</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Execute a renaming rule.<br>
        <code>POST&nbsp;/renaming/rules/:id/exec</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Workflows

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an organization workflow.<br>
        <code>POST&nbsp;/checklists/workflows</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query organization workflows.<br>
        <code>GET&nbsp;/checklists/workflows</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update an organization workflow.<br>
        <code>PUT&nbsp;/checklists/workflows/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete an organization workflow.<br>
        <code>DELETE&nbsp;/checklists/workflows/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query patient checklists within a workflow.<br>
        <code>GET&nbsp;/checklists/workflows/:id/patients/checklists</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Organization Checklist Templates

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an organization checklist template.<br>
        <code>POST&nbsp;/checklists/templates</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query organization checklist templates.<br>
        <code>GET&nbsp;/checklists/templates</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update an organization checklist template.<br>
        <code>PUT&nbsp;/checklists/templates/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete an organization checklist template.<br>
        <code>DELETE&nbsp;/checklists/templates/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

# Collections

## Core

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a collection.<br>
        <code>POST&nbsp;/collections</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Query collections.<br>
        <code>GET&nbsp;/collections</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Get a collection.<br>
        <code>GET&nbsp;/collections/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Delete a collection.<br>
        <code>DELETE&nbsp;/collections/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Update a collection.<br>
        <code>PUT&nbsp;/collections/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Update workspaces for a collection.<br>
        <code>PATCH&nbsp;/collections/:id/workspaces</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Get analysis data for a collection.<br>
        <code>GET&nbsp;/collections/:id/analysis/:tag</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Patients

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Query patients for a collection.<br>
        <code>GET&nbsp;/collections/:id/patients</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Delete patients from a collection.<br>
        <code>DELETE&nbsp;/collections/:id/workspaces/:wid/patients</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
    <tr>
      <td>Add patients to a collection.<br>
        <code>PUT&nbsp;/collections/:id/workspaces/:wid/patients</code></td>
      <td>:heavy_check_mark:&nbsp;v0.4.0</td>
    </tr>
  </tbody>
</table>

## Collection ROIs

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Query ROIs observed in collection.<br>
        <code>GET&nbsp;/collections/:id/rois</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query patients in collection with specified ROI.<br>
        <code>GET&nbsp;/collections/:id/rois/patients</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query analysis ROIs configured for a collection.<br>
        <code>GET&nbsp;/collections/:id/rois/analysis</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Adds analysis ROIs for a collection.<br>
        <code>PUT&nbsp;/collections/:id/rois/analysis</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Computed Metrics

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Query computed metrics across collection.<br>
        <code>GET&nbsp;/collections/:id/metrics/computed</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query computed metric values across collection.<br>
        <code>GET&nbsp;/collections/:id/metrics/computed/values</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Adds computed metrics across collection.<br>
        <code>PUT&nbsp;/collections/:id/metrics/computed</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Removes computed metrics across collection.<br>
        <code>DELETE&nbsp;/collections/:id/metrics/computed</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Custom Metrics

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Query custom metrics across collection.<br>
        <code>GET&nbsp;/collections/:id/metrics/custom</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query custom metric values across collection.<br>
        <code>GET&nbsp;/collections/:id/metrics/custom/values</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Bookmarks

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a collection bookmark.<br>
        <code>POST&nbsp;/collections/:id/bookmarks</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query collection bookmarks.<br>
        <code>GET&nbsp;/collections/:id/bookmarks</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete a collection bookmark.<br>
        <code>DELETE&nbsp;/collections/:id/bookmarks/:bid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update a collection bookmark.<br>
        <code>PUT&nbsp;/collections/:id/bookmarks/:bid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Collection Scorecards

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a collection scorecard.<br>
        <code>POST&nbsp;/collections/:id/metrics/sets</code></td>
      <td>:heavy_check_mark:&nbsp;v0.7.0</td>
    </tr>
    <tr>
      <td>Get a collection scorecard.<br>
        <code>GET&nbsp;/collections/:id/metrics/sets/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.7.0</td>
    </tr>
    <tr>
      <td>Query collection scorecards.<br>
        <code>GET&nbsp;/collections/:id/metrics/sets</code></td>
      <td>:heavy_check_mark:&nbsp;v0.7.0</td>
    </tr>
    <tr>
      <td>Delete a collection scorecard.<br>
        <code>DELETE&nbsp;/collections/:id/metrics/sets/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.7.0</td>
    </tr>
    <tr>
      <td>Update a collection scorecard.<br>
        <code>PUT&nbsp;/collections/:id/metrics/sets/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.7.0</td>
    </tr>
  </tbody>
</table>

# Patients

## Core

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a patient.<br>
        <code>POST&nbsp;/workspaces/:wid/patients</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Query patients.<br>
        <code>GET&nbsp;/workspaces/:wid/patients</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Get a patient.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Delete a patient.<br>
        <code>DELETE&nbsp;/workspaces/:wid/patients/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Update a patient.<br>
        <code>PUT&nbsp;/workspaces/:wid/patients/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Update patient metadata.<br>
        <code>PATCH&nbsp;/workspaces/:wid/patients/metadata</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Get patient state.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/state</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Lookup patients.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/lookup</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Update patient collections.<br>
        <code>PATCH&nbsp;/workspaces/:wid/patients/:id/collections</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Move a patient.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:id/move</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Tasks

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a patient task.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:id/tasks</code></td>
      <td>:heavy_check_mark:&nbsp;v0.13.0</td>
    </tr>
    <tr>
      <td>Query patient tasks.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/tasks</code></td>
      <td>:heavy_check_mark:&nbsp;v0.13.0</td>
    </tr>
    <tr>
      <td>Get a patient task.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/tasks/:tid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.13.0</td>
    </tr>
    <tr>
      <td>Delete (i.e., hide) a patient task.<br>
        <code>DELETE&nbsp;/workspaces/:wid/patients/:id/tasks/:tid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.13.0</td>
    </tr>
  </tbody>
</table>

## Patient Checklists

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a checklist for a patient.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:id/checklists</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query checklists for a patient.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/checklists</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Get a checklist for a patient.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/checklists/:cid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete a checklist for a patient.<br>
        <code>DELETE&nbsp;/workspaces/:wid/patients/:id/checklists/:cid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update the checklist state for a patient.<br>
        <code>PUT&nbsp;/workspaces/:wid/patients/:id/checklists/:cid/state/:sid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Checklist Items

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Add an item to a patient checklist.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update a patient checklist item.<br>
        <code>PUT&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update patient checklist items in a batch.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/update</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Order patient checklist items.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/order</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete patient checklist items.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:pid/checklists/:cid/items/delete</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Notes

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a patient note.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:id/notes</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query patient notes.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/notes</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update a patient note.<br>
        <code>PUT&nbsp;/workspaces/:wid/patients/:id/notes/:nid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete a patient note.<br>
        <code>DELETE&nbsp;/workspaces/:wid/patients/:id/notes/:nid</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Documents

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a patient document.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/:id/documents/:name</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Stream a patient document.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/documents/:did/:name</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Query patient documents.<br>
        <code>GET&nbsp;/workspaces/:wid/patients/:id/documents</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update a patient document.<br>
        <code>PUT&nbsp;/workspaces/:wid/patients/:id/documents/:did</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete a patient document.<br>
        <code>DELETE&nbsp;/workspaces/:wid/patients/:id/documents/:did</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Patient Copies

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a patient copy operation.<br>
        <code>POST&nbsp;/workspaces/:wid/patients/copies</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Gets the result of a patient copy operation.<br>
        <code>GET&nbsp;/patients/copies/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

## Studies

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Update a study.<br>
        <code>PUT&nbsp;/workspaces/:wid/studies/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

# Uploads

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an upload.<br>
        <code>POST&nbsp;/workspaces/:wid/uploads</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Query uploads.<br>
        <code>GET&nbsp;/workspaces/:wid/uploads</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Delete uploads.<br>
        <code>DELETE&nbsp;/workspaces/:wid/uploads</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Delete an upload.<br>
        <code>DELETE&nbsp;/workspaces/:wid/uploads/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Resolve conflicts in patient uploads.<br>
        <code>POST&nbsp;/workspaces/:wid/uploads/resolve</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Gets information about an upload chunk.<br>
        <code>GET&nbsp;/uploads/chunks</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Post an upload chunk.<br>
        <code>POST&nbsp;/uploads/chunks</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
  </tbody>
</table>

# SROs

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an SRO.<br>
        <code>POST&nbsp;/workspaces/:wid/sros</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Get an SRO.<br>
        <code>GET&nbsp;/workspaces/:wid/sros/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Delete an SRO.<br>
        <code>DELETE&nbsp;/workspaces/:wid/sros/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Update an SRO.<br>
        <code>PUT&nbsp;/workspaces/:wid/sros/:id</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Get the status of an SRO.<br>
        <code>GET&nbsp;/workspaces/:wid/sros/:id/status</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
    <tr>
      <td>Stream a DICOM SRO.<br>
        <code>GET&nbsp;/workspaces/:wid/sros/:id/dicom</code></td>
      <td>:x:&nbsp;Not&nbsp;Implemented</td>
    </tr>
  </tbody>
</table>

# Entities

## Core

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Update an entity.<br>
        <code>PUT&nbsp;/workspaces/:wid/entities/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.12.0</td>
    </tr>
    <tr>
      <td>Update an entity parent.<br>
        <code>PUT&nbsp;/workspaces/:wid/entities/:id/parent/:pid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.16.0</td>
    </tr>
    <tr>
      <td>Delete an entity.<br>
        <code>DELETE&nbsp;/workspaces/:wid/entities/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.8.0</td>
    </tr>
    <tr>
      <td>Update a batch of entities.<br>
        <code>PATCH&nbsp;/workspaces/:wid/entities</code></td>
      <td>:heavy_check_mark:&nbsp;v0.16.0</td>
    </tr>
  </tbody>
</table>

## Entity Scorecards

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create an entity scorecard.<br><code>POST&nbsp;/workspaces/:wid/entities/:id/metrics/sets</code></td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td>Query entity scorecards.<br><code>GET&nbsp;/workspaces/:wid/entities/:id/metrics/sets</code></td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td>Get an entity scorecard.<br><code>GET&nbsp;/workspaces/:wid/entities/:id/metrics/sets/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td>Delete an entity scorecard.<br><code>DELETE&nbsp;/workspaces/:wid/entities/:id/metrics/sets/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
    <tr>
      <td>Update an entity scorecard.<br><code>PUT&nbsp;/workspaces/:wid/entities/:id/metrics/sets/:msid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.5.0</td>
    </tr>
  </tbody>
</table>

## Image Sets

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Get an image entity.<br>
        <code>GET&nbsp;/workspaces/:wid/imagesets/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Stream a DICOM image.<br>
        <code>GET&nbsp;/workspaces/:wid/imagesets/:id/images/:iid/dicom</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Stream data for a DICOM image.<br>
        <code>GET&nbsp;/imagesets/:id/images/:tag</code></td>
      <td>:heavy_check_mark:&nbsp;v0.10.0</td>
    </tr>
  </tbody>
</table>

## Structure Sets

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a structure set.<br>
        <code>POST&nbsp;/workspaces/:wid/structuresets</code></td>
      <td>:heavy_check_mark:&nbsp;v0.14.0</td>
    </tr>
    <tr>
      <td>Get a structure set.<br>
        <code>GET&nbsp;/workspaces/:wid/structuresets/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.3.0</td>
    </tr>
    <tr>
      <td>Stream data for an ROI.<br>
        <code>GET&nbsp;/structuresets/:id/rois/:tag</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
  </tbody>
</table>

## Structure Set Drafts

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Create a structure set draft.<br>
        <code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Get a structure set draft lock.<br>
        <code>GET&nbsp;/workspaces/:wid/structuresets/:id/draft/lock</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Renew a structure set draft lock.<br>
        <code>PUT&nbsp;/workspaces/:wid/structuresets/:id/draft/lock/:lid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Release a structure set draft lock.<br>
        <code>DELETE&nbsp;/workspaces/:wid/structuresets/:id/draft/lock/:lid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Create a new draft ROI.<br>
        <code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft/rois</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Update a draft ROI.<br>
        <code>PUT&nbsp;/workspaces/:wid/structuresets/:id/draft/rois/:rid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Update data for a draft ROI.<br>
        <code>PUT&nbsp;/workspaces/:wid/structuresets/:id/draft/rois/:rid/data</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Remove a draft ROI.<br>
        <code>DELETE&nbsp;/workspaces/:wid/structuresets/:id/draft/rois/:rid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Approve a structure set draft.<br>
        <code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft/approve</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Discard a structure set draft.<br>
        <code>POST&nbsp;/workspaces/:wid/structuresets/:id/draft/discard</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
  </tbody>
</table>

## Structure Set Versions

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Query structure set versions.<br>
        <code>GET&nbsp;/workspaces/:wid/structuresets/:id/versions</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Get the status of a structure set version.<br>
        <code>GET&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid/status</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Stream structure set version DICOM file.<br>
        <code>GET&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid/dicom</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Update a structure set version.<br>
        <code>PUT&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Delete a structure set version.<br>
        <code>DELETE&nbsp;/workspaces/:wid/structuresets/:id/versions/:vid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
    <tr>
      <td>Revert to a structure set version.<br>
        <code>POST&nbsp;/workspaces/:wid/structuresets/:id/approve/:vid</code></td>
      <td>:heavy_check_mark:&nbsp;v0.6.0</td>
    </tr>
  </tbody>
</table>

## Plans

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Get a plan entity.<br>
        <code>GET&nbsp;/workspaces/:wid/plans/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Stream a DICOM plan.<br>
        <code>GET&nbsp;/workspaces/:wid/plans/:id/dicom</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Get delivery information for a plan.<br>
        <code>GET&nbsp;/plans/:id/delivery/:tag</code></td>
      <td>:heavy_check_mark:&nbsp;v0.16.0</td>
    </tr>
  </tbody>
</table>

## Doses

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Get a dose entity.<br>
        <code>GET&nbsp;/workspaces/:wid/doses/:id</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Stream a DICOM dose.<br>
        <code>GET&nbsp;/workspaces/:wid/doses/:id/dicom</code></td>
      <td>:heavy_check_mark:&nbsp;v0.2.0</td>
    </tr>
    <tr>
      <td>Get analysis information for a dose.<br>
        <code>GET&nbsp;/doses/:id/analysis/:tag</code></td>
      <td>:heavy_check_mark:&nbsp;v0.15.0</td>
    </tr>
    <tr>
      <td>Get slice data for a dose.<br>
        <code>GET&nbsp;/doses/:id/slices/:tag</code></td>
      <td>:heavy_check_mark:&nbsp;v0.10.0</td>
    </tr>
  </tbody>
</table>

## Dose Metrics

<table>
  <thead>
    <tr>
      <th>Description/Route</th>
      <th>Status</th>
    </tr>
  </thead>
    <tr>
      <td>Query metrics for a dose.<br>
        <code>GET&nbsp;/workspaces/:wid/doses/:id/metrics</code></td>
      <td>:heavy_check_mark:&nbsp;v0.16.0</td>
    </tr>
    <tr>
      <td>Update metrics for a dose.<br>
        <code>PUT&nbsp;/workspaces/:wid/doses/:id/metrics</code></td>
      <td>:heavy_check_mark:&nbsp;v0.16.0</td>
    </tr>
  </tbody>
</table>
