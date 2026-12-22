--- 
title: incident_reviews
hide_title: false
hide_table_of_contents: false
keywords:
  - incident_reviews
  - incident_reviews
  - pagerduty
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the incident_reviews resource in the pagerduty incident_reviews service using SQL"
custom_edit_url: null
image: /img/stackql-pagerduty-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>incident_reviews</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="incident_reviews" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="pagerduty.incident_reviews.incident_reviews" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

The Post-Incident Review for the specified Incident.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the Post-Incident Review. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="incident_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the Incident this Post-Incident Review describes. (example: P1234ABC)</td>
</tr>
<tr>
    <td><CopyableCode code="template_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the template this Post-Incident Review currently follows, or `null` if it does not follow one. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="action_item_count" /></td>
    <td><code>integer</code></td>
    <td>The total number of action items on this Post-Incident Review.</td>
</tr>
<tr>
    <td><CopyableCode code="ai_generated" /></td>
    <td><code>boolean</code></td>
    <td>Whether this Post-Incident Review has been through the AI draft flow.</td>
</tr>
<tr>
    <td><CopyableCode code="completed_action_item_count" /></td>
    <td><code>integer</code></td>
    <td>The number of completed action items on this Post-Incident Review.</td>
</tr>
<tr>
    <td><CopyableCode code="completed_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the Post-Incident Review was completed, or `null` if it has not been completed. (example: 2026-09-02T14:30:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the Post-Incident Review was created. (example: 2026-09-01T20:00:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="created_by" /></td>
    <td><code>string</code></td>
    <td>The ID of the User who created this Post-Incident Review, or `null` if it was not created by a User. (example: PUSER123)</td>
</tr>
<tr>
    <td><CopyableCode code="generation_status" /></td>
    <td><code>string</code></td>
    <td>Whether an AI draft is currently being generated for this Post-Incident Review. While this is `generating`, section content is still being written and the Post-Incident Review should be re-fetched to see the result.  (idle, generating) (example: idle)</td>
</tr>
<tr>
    <td><CopyableCode code="has_events" /></td>
    <td><code>boolean</code></td>
    <td>Whether the Post-Incident Review has at least one event on its timeline.</td>
</tr>
<tr>
    <td><CopyableCode code="sections" /></td>
    <td><code>array</code></td>
    <td>The sections of the Post-Incident Review, ordered by `priority`.</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>The status of the Post-Incident Review.  Moving to `completed` is rejected while any required section is still unfilled.  On accounts where completed Post-Incident Reviews are read-only, a `completed` Post-Incident Review cannot be changed until it is reopened by setting another status.  (started, in_review, completed) (example: started)</td>
</tr>
<tr>
    <td><CopyableCode code="title" /></td>
    <td><code>string</code></td>
    <td>The title of the Post-Incident Review. (example: Database outage review)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the Post-Incident Review was last modified. (example: 2026-09-01T21:02:00Z)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A page of Post-Incident Reviews on the account.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier of the Post-Incident Review. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="incident_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the Incident this Post-Incident Review describes. (example: P1234ABC)</td>
</tr>
<tr>
    <td><CopyableCode code="action_item_count" /></td>
    <td><code>integer</code></td>
    <td>The total number of action items on this Post-Incident Review.</td>
</tr>
<tr>
    <td><CopyableCode code="completed_action_item_count" /></td>
    <td><code>integer</code></td>
    <td>The number of completed action items on this Post-Incident Review.</td>
</tr>
<tr>
    <td><CopyableCode code="completed_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the Post-Incident Review was completed, or `null` if it has not been completed. (example: 2026-09-02T14:30:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the Post-Incident Review was created. (example: 2026-09-01T20:00:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>The status of the Post-Incident Review. (started, in_review, completed) (example: started)</td>
</tr>
<tr>
    <td><CopyableCode code="title" /></td>
    <td><code>string</code></td>
    <td>The title of the Post-Incident Review. (example: Database outage review)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the Post-Incident Review was last modified. (example: 2026-09-01T21:02:00Z)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Get the Post-Incident Review for the specified Incident.&lt;br /&gt;&lt;br /&gt;A Post-Incident Review is a structured, post-resolution record of what happened during an Incident. Each Incident has at most one Post-Incident Review.&lt;br /&gt;&lt;br /&gt;Returns `404` if the Incident has no Post-Incident Review, or if the caller cannot see it.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-cursor"><code>cursor</code></a>, <a href="#parameter-status"><code>status</code></a>, <a href="#parameter-status_not"><code>status_not</code></a>, <a href="#parameter-status_not_empty"><code>status_not_empty</code></a>, <a href="#parameter-created_since"><code>created_since</code></a>, <a href="#parameter-created_until"><code>created_until</code></a>, <a href="#parameter-has_open_action_items"><code>has_open_action_items</code></a></td>
    <td>List the Post-Incident Reviews on the account, newest first by creation time.&lt;br /&gt;&lt;br /&gt;Only Post-Incident Reviews on Incidents the caller can see are returned. Each entry is a summary; fetch the Post-Incident Review by its Incident to get its sections.&lt;br /&gt;&lt;br /&gt;This endpoint uses cursor pagination. Omit `cursor` for the first page, then pass the `next_cursor` from the previous response until it is `null`.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-title"><code>title</code></a></td>
    <td></td>
    <td>Create a Post-Incident Review for the specified Incident.&lt;br /&gt;&lt;br /&gt;An Incident can have at most one Post-Incident Review, so this returns `400` if the Incident already has one. A caller that wants create-or-fetch behaviour should fall back to `GET` on failure.&lt;br /&gt;&lt;br /&gt;The new Post-Incident Review follows the account's default template, which determines its sections.&lt;br /&gt;&lt;br /&gt;When called with a User API token, the caller owns the new Post-Incident Review. An account API key may name an owner with `owner_user_id`.&lt;br /&gt;&lt;br /&gt;Returns `400` if `owner_user_id` is not a User on the account, or if a User API token names someone other than the caller.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.write`&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Update the Post-Incident Review for the specified Incident.&lt;br /&gt;&lt;br /&gt;This is a partial update: an omitted field leaves the current value unchanged.&lt;br /&gt;&lt;br /&gt;Moving `status` to `completed` is rejected with `409` while any required section is still unfilled.&lt;br /&gt;&lt;br /&gt;On accounts where completed Post-Incident Reviews are read-only, any other change to a `completed` Post-Incident Review is rejected with `409` until it is reopened by setting `status` to another value. Completing or reopening a Post-Incident Review requires permission to complete it, or the request is rejected with `403`.&lt;br /&gt;&lt;br /&gt;`409` is also returned if the Post-Incident Review is locked, or if it uses a format this version of the API cannot edit.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.write`&lt;br /&gt;</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The ID of the resource.</td>
</tr>
<tr id="parameter-created_since">
    <td><CopyableCode code="created_since" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only return results created on or after this time.</td>
</tr>
<tr id="parameter-created_until">
    <td><CopyableCode code="created_until" /></td>
    <td><code>string (date-time)</code></td>
    <td>Only return results created on or before this time.</td>
</tr>
<tr id="parameter-cursor">
    <td><CopyableCode code="cursor" /></td>
    <td><code>string</code></td>
    <td>Optional parameter used to request the "next" set of results from an API.  The value provided here is most commonly obtained from the `next_cursor` field of the previous request.  When no value is provided, the request starts at the beginning of the result set. </td>
</tr>
<tr id="parameter-has_open_action_items">
    <td><CopyableCode code="has_open_action_items" /></td>
    <td><code>boolean</code></td>
    <td>When `true`, only return Post-Incident Reviews that have at least one action item that is not complete.</td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer</code></td>
    <td>The number of results per page.</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>array</code></td>
    <td>Only return Post-Incident Reviews with one of these statuses. Repeat the parameter to pass more than one.</td>
</tr>
<tr id="parameter-status_not">
    <td><CopyableCode code="status_not" /></td>
    <td><code>array</code></td>
    <td>Exclude Post-Incident Reviews with any of these statuses. Repeat the parameter to pass more than one.</td>
</tr>
<tr id="parameter-status_not_empty">
    <td><CopyableCode code="status_not_empty" /></td>
    <td><code>boolean</code></td>
    <td>When `true`, only return Post-Incident Reviews that have a status set.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Get the Post-Incident Review for the specified Incident.&lt;br /&gt;&lt;br /&gt;A Post-Incident Review is a structured, post-resolution record of what happened during an Incident. Each Incident has at most one Post-Incident Review.&lt;br /&gt;&lt;br /&gt;Returns `404` if the Incident has no Post-Incident Review, or if the caller cannot see it.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;

```sql
SELECT
id,
incident_id,
template_id,
action_item_count,
ai_generated,
completed_action_item_count,
completed_at,
created_at,
created_by,
generation_status,
has_events,
sections,
status,
title,
updated_at
FROM pagerduty.incident_reviews.incident_reviews
WHERE id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List the Post-Incident Reviews on the account, newest first by creation time.&lt;br /&gt;&lt;br /&gt;Only Post-Incident Reviews on Incidents the caller can see are returned. Each entry is a summary; fetch the Post-Incident Review by its Incident to get its sections.&lt;br /&gt;&lt;br /&gt;This endpoint uses cursor pagination. Omit `cursor` for the first page, then pass the `next_cursor` from the previous response until it is `null`.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;

```sql
SELECT
id,
incident_id,
action_item_count,
completed_action_item_count,
completed_at,
created_at,
status,
title,
updated_at
FROM pagerduty.incident_reviews.incident_reviews
WHERE limit = '{{ limit }}'
AND cursor = '{{ cursor }}'
AND status = '{{ status }}'
AND status_not = '{{ status_not }}'
AND status_not_empty = '{{ status_not_empty }}'
AND created_since = '{{ created_since }}'
AND created_until = '{{ created_until }}'
AND has_open_action_items = '{{ has_open_action_items }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Create a Post-Incident Review for the specified Incident.&lt;br /&gt;&lt;br /&gt;An Incident can have at most one Post-Incident Review, so this returns `400` if the Incident already has one. A caller that wants create-or-fetch behaviour should fall back to `GET` on failure.&lt;br /&gt;&lt;br /&gt;The new Post-Incident Review follows the account's default template, which determines its sections.&lt;br /&gt;&lt;br /&gt;When called with a User API token, the caller owns the new Post-Incident Review. An account API key may name an owner with `owner_user_id`.&lt;br /&gt;&lt;br /&gt;Returns `400` if `owner_user_id` is not a User on the account, or if a User API token names someone other than the caller.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.write`&lt;br /&gt;

```sql
INSERT INTO pagerduty.incident_reviews.incident_reviews (
title,
owner_user_id,
id
)
SELECT 
'{{ title }}' /* required */,
'{{ owner_user_id }}',
'{{ id }}'
RETURNING
incident_review,
warnings
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: incident_reviews
  props:
    - name: id
      value: "{{ id }}"
      description: Required parameter for the incident_reviews resource.
    - name: title
      value: "{{ title }}"
      description: |
        The title of the Post-Incident Review.
    - name: owner_user_id
      value: "{{ owner_user_id }}"
      description: |
        The ID of the User who should own the Post-Incident Review. Only for account API keys, whose Post-Incident Reviews would otherwise have no owner; with a User API token the caller is the owner, and naming anyone else is rejected with \`400\`. The User must belong to the account. Ignored unless the account has per-review permissions.
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="replace"
    values={[
        { label: 'replace', value: 'replace' }
    ]}
>
<TabItem value="replace">

Update the Post-Incident Review for the specified Incident.&lt;br /&gt;&lt;br /&gt;This is a partial update: an omitted field leaves the current value unchanged.&lt;br /&gt;&lt;br /&gt;Moving `status` to `completed` is rejected with `409` while any required section is still unfilled.&lt;br /&gt;&lt;br /&gt;On accounts where completed Post-Incident Reviews are read-only, any other change to a `completed` Post-Incident Review is rejected with `409` until it is reopened by setting `status` to another value. Completing or reopening a Post-Incident Review requires permission to complete it, or the request is rejected with `403`.&lt;br /&gt;&lt;br /&gt;`409` is also returned if the Post-Incident Review is locked, or if it uses a format this version of the API cannot edit.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.write`&lt;br /&gt;

```sql
REPLACE pagerduty.incident_reviews.incident_reviews
SET 
title = '{{ title }}',
status = '{{ status }}'
WHERE 
id = '{{ id }}' --required
RETURNING
incident_review,
warnings;
```
</TabItem>
</Tabs>
