--- 
title: incident_review_markers
hide_title: false
hide_table_of_contents: false
keywords:
  - incident_review_markers
  - incident_reviews
  - pagerduty
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the incident_review_markers resource in the pagerduty incident_reviews service using SQL"
custom_edit_url: null
image: /img/stackql-pagerduty-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>incident_review_markers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="incident_review_markers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="pagerduty.incident_reviews.incident_review_markers" /></td></tr>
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

The marker.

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
    <td>The unique identifier of the marker. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="incident_review_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the Post-Incident Review this marker was added to. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="ai_generated" /></td>
    <td><code>boolean</code></td>
    <td>Whether AI created the marker.</td>
</tr>
<tr>
    <td><CopyableCode code="attachments" /></td>
    <td><code>array</code></td>
    <td>The files the marker cites. They can't be downloaded through this API.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the marker was created. (example: 2026-09-01T20:00:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="end_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the moment ended, or `null` if not set. (example: 2026-09-01T20:04:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="events" /></td>
    <td><code>array</code></td>
    <td>The events the marker cites, oldest first.</td>
</tr>
<tr>
    <td><CopyableCode code="start_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the moment began, or `null` if not set. (example: 2026-09-01T19:51:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="summary" /></td>
    <td><code>string</code></td>
    <td>A summary of the marker, or `null` if there is none. (example: Impact began when the error-budget burn rate reached four times its target.)</td>
</tr>
<tr>
    <td><CopyableCode code="title" /></td>
    <td><code>string</code></td>
    <td>The title of the marker. (example: Customer-reported impact update)</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The name of the marker type. Note that unlike most PagerDuty resources, this is a customer-configurable marker type name rather than a string identifying the schema of the object.  (example: Key Moment)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the marker was last updated. (example: 2026-09-01T20:00:00Z)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A page of markers.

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
    <td>The unique identifier of the marker. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="incident_review_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the Post-Incident Review this marker was added to. (example: AGOBAMKTT5Z3RO7CR7T2ZGSMJA)</td>
</tr>
<tr>
    <td><CopyableCode code="ai_generated" /></td>
    <td><code>boolean</code></td>
    <td>Whether AI created the marker.</td>
</tr>
<tr>
    <td><CopyableCode code="attachments" /></td>
    <td><code>array</code></td>
    <td>The files the marker cites. They can't be downloaded through this API.</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>The time the marker was created. (example: 2026-09-01T20:00:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="end_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the moment ended, or `null` if not set. (example: 2026-09-01T20:04:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="events" /></td>
    <td><code>array</code></td>
    <td>The events the marker cites, oldest first.</td>
</tr>
<tr>
    <td><CopyableCode code="start_time" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the moment began, or `null` if not set. (example: 2026-09-01T19:51:00Z)</td>
</tr>
<tr>
    <td><CopyableCode code="summary" /></td>
    <td><code>string</code></td>
    <td>A summary of the marker, or `null` if there is none. (example: Impact began when the error-budget burn rate reached four times its target.)</td>
</tr>
<tr>
    <td><CopyableCode code="title" /></td>
    <td><code>string</code></td>
    <td>The title of the marker. (example: Customer-reported impact update)</td>
</tr>
<tr>
    <td><CopyableCode code="type" /></td>
    <td><code>string</code></td>
    <td>The name of the marker type. Note that unlike most PagerDuty resources, this is a customer-configurable marker type name rather than a string identifying the schema of the object.  (example: Key Moment)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>When the marker was last updated. (example: 2026-09-01T20:00:00Z)</td>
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
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-marker_id"><code>marker_id</code></a></td>
    <td></td>
    <td>Get a marker in the Incident Narrative of the Post-Incident Review for the specified Incident. If a Slack channel or Microsoft Teams chat is removed from the Post-Incident Review, markers no longer return its messages.&lt;br /&gt;&lt;br /&gt;Returns `404` when the Incident has no Post-Incident Review, the marker isn't on it, or the caller can't see it.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-id"><code>id</code></a></td>
    <td><a href="#parameter-limit"><code>limit</code></a>, <a href="#parameter-cursor"><code>cursor</code></a></td>
    <td>List the markers in the Incident Narrative of the Post-Incident Review for the specified Incident, ordered by `start_time`. Markers without one come last. Each marker includes the events and attachments it cites.&lt;br /&gt;&lt;br /&gt;If a Slack channel or Microsoft Teams chat is removed from the Post-Incident Review, markers no longer return its messages.&lt;br /&gt;&lt;br /&gt;Returns an empty list when there are no markers, and `404` when the Incident has no Post-Incident Review or the caller can't see it.&lt;br /&gt;&lt;br /&gt;This endpoint uses cursor pagination. Omit `cursor` for the first page, then pass the `next_cursor` from the previous response until it is `null`.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-title"><code>title</code></a>, <a href="#parameter-notes"><code>notes</code></a></td>
    <td></td>
    <td>Add a marker to the Incident Narrative of the Post-Incident Review for the specified Incident. A marker highlights a key moment, such as when impact began. Each entry in `notes` becomes its own event on the marker.&lt;br /&gt;&lt;br /&gt;Returns `404` when the Incident has no Post-Incident Review, or if the caller cannot see it, and `409` when the Post-Incident Review is `completed` and must be reopened first.&lt;br /&gt;&lt;br /&gt;`409` is also returned if the Post-Incident Review is locked, or if it uses a format this version of the API cannot edit.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.write`&lt;br /&gt;</td>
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
<tr id="parameter-marker_id">
    <td><CopyableCode code="marker_id" /></td>
    <td><code>string</code></td>
    <td>The ID of the marker.</td>
</tr>
<tr id="parameter-cursor">
    <td><CopyableCode code="cursor" /></td>
    <td><code>string</code></td>
    <td>Optional parameter used to request the "next" set of results from an API.  The value provided here is most commonly obtained from the `next_cursor` field of the previous request.  When no value is provided, the request starts at the beginning of the result set. </td>
</tr>
<tr id="parameter-limit">
    <td><CopyableCode code="limit" /></td>
    <td><code>integer</code></td>
    <td>The number of markers per page.</td>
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

Get a marker in the Incident Narrative of the Post-Incident Review for the specified Incident. If a Slack channel or Microsoft Teams chat is removed from the Post-Incident Review, markers no longer return its messages.&lt;br /&gt;&lt;br /&gt;Returns `404` when the Incident has no Post-Incident Review, the marker isn't on it, or the caller can't see it.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;

```sql
SELECT
id,
incident_review_id,
ai_generated,
attachments,
created_at,
end_time,
events,
start_time,
summary,
title,
type,
updated_at
FROM pagerduty.incident_reviews.incident_review_markers
WHERE id = '{{ id }}' -- required
AND marker_id = '{{ marker_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List the markers in the Incident Narrative of the Post-Incident Review for the specified Incident, ordered by `start_time`. Markers without one come last. Each marker includes the events and attachments it cites.&lt;br /&gt;&lt;br /&gt;If a Slack channel or Microsoft Teams chat is removed from the Post-Incident Review, markers no longer return its messages.&lt;br /&gt;&lt;br /&gt;Returns an empty list when there are no markers, and `404` when the Incident has no Post-Incident Review or the caller can't see it.&lt;br /&gt;&lt;br /&gt;This endpoint uses cursor pagination. Omit `cursor` for the first page, then pass the `next_cursor` from the previous response until it is `null`.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.read`&lt;br /&gt;

```sql
SELECT
id,
incident_review_id,
ai_generated,
attachments,
created_at,
end_time,
events,
start_time,
summary,
title,
type,
updated_at
FROM pagerduty.incident_reviews.incident_review_markers
WHERE id = '{{ id }}' -- required
AND limit = '{{ limit }}'
AND cursor = '{{ cursor }}'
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

Add a marker to the Incident Narrative of the Post-Incident Review for the specified Incident. A marker highlights a key moment, such as when impact began. Each entry in `notes` becomes its own event on the marker.&lt;br /&gt;&lt;br /&gt;Returns `404` when the Incident has no Post-Incident Review, or if the caller cannot see it, and `409` when the Post-Incident Review is `completed` and must be reopened first.&lt;br /&gt;&lt;br /&gt;`409` is also returned if the Post-Incident Review is locked, or if it uses a format this version of the API cannot edit.&lt;br /&gt;&lt;br /&gt;Scoped OAuth requires: `incident_reviews.write`&lt;br /&gt;

```sql
INSERT INTO pagerduty.incident_reviews.incident_review_markers (
title,
type,
notes,
id
)
SELECT 
'{{ title }}' /* required */,
'{{ type }}',
'{{ notes }}' /* required */,
'{{ id }}'
RETURNING
marker
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: incident_review_markers
  props:
    - name: id
      value: "{{ id }}"
      description: Required parameter for the incident_review_markers resource.
    - name: title
      value: "{{ title }}"
      description: |
        The title of the marker.
    - name: type
      value: "{{ type }}"
      description: |
        The name of an existing marker type. Defaults to \`Key Moment\` if omitted.
    - name: notes
      value:
        - "{{ notes }}"
      description: |
        One or more notes to attach to the marker as supporting evidence. Each note becomes its own event on the marker.
`}</CodeBlock>

</TabItem>
</Tabs>
