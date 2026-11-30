---
keywords:
title: DNS Routes
description: Learn how tenant administrators create and manage DNS routes in Environment Operations Center to route traffic to application endpoints across environments with routing policies such as failover and weighted routing.
---
# DNS routes

A DNS route gives an application endpoint a single DNS name and routes the traffic for that name to the same endpoint in one or more environments. For example, a failover route sends traffic to the endpoint in a primary environment and switches to a secondary environment when the primary becomes unhealthy. This guide explains how to view, create, and manage DNS routes.

> [!note] DNS routes are available only when they are enabled for your tenant. Tenant administrators can create DNS routes. Other users can view and manage routes only for the environments they have access to.

## Getting started

To open the *DNS Routes* screen, select **DNS Routes** in the left navigation.

The screen lists your DNS route groups. Use the view toggle to switch between the following views:

- **Table** — a compact list with one row per route group.
- **Expanded** — a tree that shows the environments grouped under each route.
- **Endpoints** — a flat list of the individual endpoints behind your routes.

### Search and filter routes

- Use the search bar to find a route group by name, DNS prefix, or target.
- Use the **filters** control to filter by health status or routing policy.
- Select the star icon next to a route group to add it to your favorites, then select **Favorites Only** to show only your favorite routes.

## Create a DNS route

Select **New** to open the *Create DNS Route* drawer. The drawer walks you through four steps.

### Step 1: Choose routing policy

Select how Environment Operations Center routes traffic for the DNS name. Policies that are not yet available for your tenant are greyed out.

| Routing policy | What it does |
| -------------- | ------------ |
| **Failover** | Routes traffic to a primary environment and switches automatically to a secondary environment when the primary becomes unhealthy (active-passive routing). |
| **Weighted** | Distributes traffic across environments by the percentage weight you assign to each one. |
| **Geolocation** | Routes users to environments based on their geographic location — continent, country, or subdivision. |
| **Simple** | Routes traffic to a single environment without specialized routing logic. |
| **Latency** | Routes users to the environment with the lowest network latency. |
| **IP-Based** | Routes traffic based on the source IP address (IP CIDR) of the user. |
| **Geoproximity** | Routes users based on the distance between them and your resources, with an optional bias from -99 to 99 that expands or shrinks the area served by each resource. |

### Step 2: Configuration

Select the **Application**, the **Endpoint**, and the **Environments** that serve the traffic, then complete the settings for the policy you chose. For example:

- **Failover** — select the **Primary Environment** and the **Secondary Environment**. Use the switch control to swap them.
- **Weighted** — assign a percentage to each environment.
- **Geolocation** — select a **Location Type** and a **Location** for each environment.

### Step 3: DNS route details

Enter the **DNS Route Name**, a **Display Name**, the **DNS Prefix**, and the **DNS Suffix** (the hosted zone). The **Full URL** shows the fully qualified domain name that the route will use.

### Step 4: Review & Create

Review the summary, then select **Create**.

## Manage DNS routes

Open the **Options** (**...**) menu on a route group to:

- **Edit** the route group's settings.
- **Enable** or **Disable** routing traffic for the group.
- **Delete** the route group.

Each endpoint row inside a route group also has an **Enable**/**Disable** toggle. If you have access to only some of a route's environments, the group-level toggle is disabled; manage the individual environment endpoints instead.

To enable, disable, or delete several routes at once, see [bulk actions](../bulk-actions/bulk-actions.md#dns-routes).

## Next steps

After reading this guide, you can create a DNS route and manage its endpoints. To learn more about application endpoints, see [application endpoints](../environments/applications/endpoints-overview.md).
