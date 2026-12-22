--- 
title: networks
hide_title: false
hide_table_of_contents: false
keywords:
  - networks
  - networking
  - confluent
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the networks resource in the confluent networking service using SQL"
custom_edit_url: null
image: /img/stackql-confluent-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>networks</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="networks" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="confluent.networking.networks" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_networking_v1_network"
    values={[
        { label: 'get_networking_v1_network', value: 'get_networking_v1_network' },
        { label: 'list_networking_v1_networks', value: 'list_networking_v1_networks' }
    ]}
>
<TabItem value="get_networking_v1_network">

Network.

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
    <td>ID is the "natural identifier" for an object within its scope/namespace; it is normally unique across time but not space. That is, you can assume that the ID will not be reclaimed and reused after an object is deleted ("time"); however, it may collide with IDs for other object `kinds` or objects of the same `kind` within a different scope/namespace ("space"). (example: dlz-f3a90de)</td>
</tr>
<tr>
    <td><CopyableCode code="api_version" /></td>
    <td><code>string</code></td>
    <td>APIVersion defines the schema version of this representation of a resource. (networking/v1)</td>
</tr>
<tr>
    <td><CopyableCode code="kind" /></td>
    <td><code>string</code></td>
    <td>Kind defines the object this REST resource represents. (Network)</td>
</tr>
<tr>
    <td><CopyableCode code="metadata" /></td>
    <td><code>object</code></td>
    <td>ObjectMeta is metadata that all persisted resources must have, which includes all objects users must create.</td>
</tr>
<tr>
    <td><CopyableCode code="spec" /></td>
    <td><code>object</code></td>
    <td>The desired state of the Network</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>object</code></td>
    <td>The status of the Network</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list_networking_v1_networks">

Network.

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
    <td>ID is the "natural identifier" for an object within its scope/namespace; it is normally unique across time but not space. That is, you can assume that the ID will not be reclaimed and reused after an object is deleted ("time"); however, it may collide with IDs for other object `kinds` or objects of the same `kind` within a different scope/namespace ("space"). (example: dlz-f3a90de)</td>
</tr>
<tr>
    <td><CopyableCode code="api_version" /></td>
    <td><code>string</code></td>
    <td>APIVersion defines the schema version of this representation of a resource. (networking/v1)</td>
</tr>
<tr>
    <td><CopyableCode code="kind" /></td>
    <td><code>string</code></td>
    <td>Kind defines the object this REST resource represents. (Network)</td>
</tr>
<tr>
    <td><CopyableCode code="metadata" /></td>
    <td><code>object</code></td>
    <td>ObjectMeta is metadata that all persisted resources must have, which includes all objects users must create.</td>
</tr>
<tr>
    <td><CopyableCode code="spec" /></td>
    <td><code>object</code></td>
    <td>The desired state of the Network</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>object</code></td>
    <td>The status of the Network</td>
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
    <td><a href="#get_networking_v1_network"><CopyableCode code="get_networking_v1_network" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-environment"><code>environment</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Make a request to read a network.</td>
</tr>
<tr>
    <td><a href="#list_networking_v1_networks"><CopyableCode code="list_networking_v1_networks" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-environment"><code>environment</code></a></td>
    <td><a href="#parameter-spec.display_name"><code>spec.display_name</code></a>, <a href="#parameter-spec.cloud"><code>spec.cloud</code></a>, <a href="#parameter-spec.region"><code>spec.region</code></a>, <a href="#parameter-spec.connection_types"><code>spec.connection_types</code></a>, <a href="#parameter-spec.cidr"><code>spec.cidr</code></a>, <a href="#parameter-status.phase"><code>status.phase</code></a>, <a href="#parameter-page_size"><code>page_size</code></a>, <a href="#parameter-page_token"><code>page_token</code></a></td>
    <td>Retrieve a sorted, filtered, paginated list of all networks.</td>
</tr>
<tr>
    <td><a href="#create_networking_v1_network"><CopyableCode code="create_networking_v1_network" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-spec"><code>spec</code></a></td>
    <td></td>
    <td>Make a request to create a network.</td>
</tr>
<tr>
    <td><a href="#update_networking_v1_network"><CopyableCode code="update_networking_v1_network" /></a></td>
    <td><CopyableCode code="update" /></td>
    <td><a href="#parameter-id"><code>id</code></a>, <a href="#parameter-spec"><code>spec</code></a></td>
    <td></td>
    <td>Make a request to update a network.<br /><br /></td>
</tr>
<tr>
    <td><a href="#delete_networking_v1_network"><CopyableCode code="delete_networking_v1_network" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-environment"><code>environment</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Make a request to delete a network.</td>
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
<tr id="parameter-environment">
    <td><CopyableCode code="environment" /></td>
    <td><code>string</code></td>
    <td>Scope the operation to the given environment. (example: env-00000)</td>
</tr>
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>The unique identifier for the network.</td>
</tr>
<tr id="parameter-page_size">
    <td><CopyableCode code="page_size" /></td>
    <td><code>integer</code></td>
    <td>A pagination size for collection requests.</td>
</tr>
<tr id="parameter-page_token">
    <td><CopyableCode code="page_token" /></td>
    <td><code>string</code></td>
    <td>An opaque pagination token for collection requests.</td>
</tr>
<tr id="parameter-spec.cidr">
    <td><CopyableCode code="spec.cidr" /></td>
    <td><code>array</code></td>
    <td>Filter the results by exact match for spec.cidr. Pass multiple times to see results matching any of the values. (example: [10.200.0.0/16])</td>
</tr>
<tr id="parameter-spec.cloud">
    <td><CopyableCode code="spec.cloud" /></td>
    <td><code>array</code></td>
    <td>Filter the results by exact match for spec.cloud. Pass multiple times to see results matching any of the values. (example: [GCP, AWS])</td>
</tr>
<tr id="parameter-spec.connection_types">
    <td><CopyableCode code="spec.connection_types" /></td>
    <td><code>array</code></td>
    <td>Filter the results by exact match for spec.connection_types. Pass multiple times to see results matching any of the values. (example: [peering, privatelink])</td>
</tr>
<tr id="parameter-spec.display_name">
    <td><CopyableCode code="spec.display_name" /></td>
    <td><code>array</code></td>
    <td>Filter the results by exact match for spec.display_name. Pass multiple times to see results matching any of the values. (example: [prod-gcp-us-central1, prod-aws-us-east1])</td>
</tr>
<tr id="parameter-spec.region">
    <td><CopyableCode code="spec.region" /></td>
    <td><code>array</code></td>
    <td>Filter the results by exact match for spec.region. Pass multiple times to see results matching any of the values. (example: [us-central1, us-east-1])</td>
</tr>
<tr id="parameter-status.phase">
    <td><CopyableCode code="status.phase" /></td>
    <td><code>array</code></td>
    <td>Filter the results by exact match for status.phase. Pass multiple times to see results matching any of the values. (example: [PROVISIONING, READY])</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_networking_v1_network"
    values={[
        { label: 'get_networking_v1_network', value: 'get_networking_v1_network' },
        { label: 'list_networking_v1_networks', value: 'list_networking_v1_networks' }
    ]}
>
<TabItem value="get_networking_v1_network">

Make a request to read a network.

```sql
SELECT
id,
api_version,
kind,
metadata,
spec,
status
FROM confluent.networking.networks
WHERE environment = '{{ environment }}' -- required
AND id = '{{ id }}' -- required
;
```
</TabItem>
<TabItem value="list_networking_v1_networks">

Retrieve a sorted, filtered, paginated list of all networks.

```sql
SELECT
id,
api_version,
kind,
metadata,
spec,
status
FROM confluent.networking.networks
WHERE environment = '{{ environment }}' -- required
AND spec.display_name = '{{ spec.display_name }}'
AND spec.cloud = '{{ spec.cloud }}'
AND spec.region = '{{ spec.region }}'
AND spec.connection_types = '{{ spec.connection_types }}'
AND spec.cidr = '{{ spec.cidr }}'
AND status.phase = '{{ status.phase }}'
AND page_size = '{{ page_size }}'
AND page_token = '{{ page_token }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create_networking_v1_network"
    values={[
        { label: 'create_networking_v1_network', value: 'create_networking_v1_network' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create_networking_v1_network">

Make a request to create a network.

```sql
INSERT INTO confluent.networking.networks (
spec
)
SELECT 
'{{ spec }}' /* required */
RETURNING
id,
api_version,
kind,
metadata,
spec,
status
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: networks
  props:
    - name: spec
      description: |
        The desired state of the Network
      value:
        display_name: "{{ display_name }}"
        cloud: "{{ cloud }}"
        region: "{{ region }}"
        connection_types:
          - "{{ connection_types }}"
        cidr: "{{ cidr }}"
        zones:
          - "{{ zones }}"
        zones_info:
          - zone_id: "{{ zone_id }}"
            cidr: "{{ cidr }}"
        dns_config:
          resolution: "{{ resolution }}"
        reserved_cidr: "{{ reserved_cidr }}"
        environment:
          id: "{{ id }}"
          environment: "{{ environment }}"
          related: "{{ related }}"
          resource_name: "{{ resource_name }}"
          api_version: "{{ api_version }}"
          kind: "{{ kind }}"
        gateway:
          id: "{{ id }}"
          environment: "{{ environment }}"
          related: "{{ related }}"
          resource_name: "{{ resource_name }}"
          api_version: "{{ api_version }}"
          kind: "{{ kind }}"
`}</CodeBlock>

</TabItem>
</Tabs>


## `UPDATE` examples

<Tabs
    defaultValue="update_networking_v1_network"
    values={[
        { label: 'update_networking_v1_network', value: 'update_networking_v1_network' }
    ]}
>
<TabItem value="update_networking_v1_network">

Make a request to update a network.<br /><br />

```sql
UPDATE confluent.networking.networks
SET 
spec = '{{ spec }}'
WHERE 
id = '{{ id }}' --required
AND spec = '{{ spec }}' --required
RETURNING
id,
api_version,
kind,
metadata,
spec,
status;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete_networking_v1_network"
    values={[
        { label: 'delete_networking_v1_network', value: 'delete_networking_v1_network' }
    ]}
>
<TabItem value="delete_networking_v1_network">

Make a request to delete a network.

```sql
DELETE FROM confluent.networking.networks
WHERE environment = '{{ environment }}' --required
AND id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
