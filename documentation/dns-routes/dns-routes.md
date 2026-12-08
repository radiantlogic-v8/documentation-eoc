---
keywords:
title: DNS Routes
description: Learn how tenant administrators create and manage DNS routes in Environment Operations Center to route traffic to application endpoints across environments with routing policies such as failover and weighted routing.
---
# DNS routes

A DNS route gives an application endpoint a single DNS name and routes the traffic for that name to the same endpoint in one or more environments. Clients and applications use the DNS route URL instead of the individual environment endpoint URLs, and Environment Operations Center sends each request to an environment based on the routing policy you choose.

The most common use is disaster recovery. A failover route sends traffic to the endpoint in a primary environment and switches to a secondary environment when the primary becomes unhealthy. You can also take an environment out of the route before you patch or upgrade it, so that its traffic goes to the other environment.

This guide explains how to view, create, and manage DNS routes.

> [!note] DNS routes are available only when they are enabled for your tenant. Tenant administrators can create DNS routes. Other users can view and manage routes only for the environments they have access to.

## Before you begin

All environments in a DNS route must run the same application. They are copies of the same application, hosted in different locations.

## Getting started

To open the *DNS Routes* screen, select **DNS Routes** in the left navigation.

The screen lists your DNS route groups. Each row shows the route **Name**, the **DNS** name, the **Endpoint**, the **Application**, the **Environments**, the **Routing Policy**, the **Health**, the **Status**, and the **Owner**. Expand a row to see each environment in the route with its **Endpoint URL**, **Status**, **Health**, **Uptime %**, and **Priority** (for example, **Primary** or **Secondary** in a failover route).

![The DNS Routes screen with a failover route expanded to show its primary and secondary environments](images/dns-routes-list-failover.png)

Use the view toggle to switch between the following views:

- **Table** — a compact list with one row per route group.
- **Expanded** — a tree that shows the environments grouped under each route.
- **Endpoints** — a flat list of the individual endpoints behind your routes.

### Search and filter routes

- Use the search bar to find a route group by name, DNS prefix, or target.
- Use the **filters** control to filter by health status or routing policy.
- Select the star icon next to a route group to add it to your favorites, then select **Favorites Only** to show only your favorite routes.

## Create a DNS route

Select **+ New DNS Route** to open the *Create DNS Route* drawer. The drawer walks you through four steps.

### Step 1: Choose routing policy

Select how Environment Operations Center routes traffic for the DNS name. Policies that are not yet available for your tenant are greyed out.

![Step 1 of the Create DNS Route drawer, showing the routing policies](images/dns-route-step1-routing-policy.png)

| Routing policy | What it does |
| -------------- | ------------ |
| **Failover** | Routes traffic to a primary environment and switches automatically to a secondary environment when the primary becomes unhealthy (active-passive routing). |
| **Weighted** | Distributes traffic across environments by the percentage weight you assign to each one. |
| **Geolocation** | Routes users to environments based on their geographic location — continent, country, or subdivision. For example, route clients in the east to an eastern environment and clients in the west to a western one (active-active routing). |
| **Simple** | Routes traffic to a single environment without specialized routing logic. |
| **Latency** | Routes users to the environment with the lowest network latency. |
| **IP-Based** | Routes traffic based on the source IP address (IP CIDR) of the user. |
| **Geoproximity** | Routes users based on the distance between them and your resources, with an optional bias from -99 to 99 that expands or shrinks the area served by each resource. |

Select **Next**.

### Step 2: Configuration

1. Select the **Application**, for example **Identity Data Management**.
2. Select the **Endpoint**, for example **REST**.
3. Complete the settings for the policy you chose:
   - **Failover** — select the **Primary Environment** and the **Secondary Environment**. To swap them, select the swap icon next to the fields.
   - **Weighted** — select the **Environments**, then enter a percentage for each one. The weights must total 100%. For example, 30%, 60%, and 10% across three environments.
   - **Geolocation** — select the **Environments**, then select a **Location Type** (for example, **Continent**) and a **Location** (for example, **Asia** or **Europe**) for each environment.
   - **IP-Based** — select the **Environments**, then select **+ Add IP CIDR** for each environment and enter the IP CIDR ranges whose traffic goes to that environment.
   - **Geoproximity** — select the **Environments**, then select a **Location** (a region, for example **Asia Pacific (Sydney)**) and enter a **Bias** for each environment.
4. Select **Next**.

> [!tip] You can create more than one DNS route on the same environments. For example, you can create a failover route and a weighted route for the same endpoint and environments.

> [!note] Weighted routing sends requests from the same clients to different environments. If clients write data, the data must replicate between environments before another request reads it, so weighted routing is rarely a good fit for write operations.

### Step 3: DNS route details

1. Enter the **DNS Route Name** (up to 40 characters).
2. Select the **DNS Suffix** (the hosted zone). By default, this is the DNS suffix of your Environment Operations Center. Custom (vanity) DNS suffixes are available on request.
3. Enter the **DNS Prefix** (up to 30 characters).

The **Full URL** shows the fully qualified domain name that the route will use: `<dns-prefix>.<dns-suffix>`.

![Step 3 of the Create DNS Route drawer, showing the DNS route name, suffix, prefix, and full URL](images/dns-route-step3-details.png)

Select **Next**.

### Step 4: Review & Create

Review the **Configuration** and **DNS Route Details** summaries. To change a section, select its edit icon. Then select **Create**.

It takes a few minutes to create the DNS route. While it's being created, the **Health** column shows the progress. When it's done, the route shows **Healthy** and **Enabled**.

## Use the DNS route

Point your clients and applications at the route's **Full URL** (shown in the **DNS** column). Requests to that URL go to an environment based on the routing policy. For example, with a failover route, all requests go to the primary environment. If the primary stops, requests go to the secondary environment and the DNS route URL keeps working.

The application's own endpoint URLs don't change. You can still reach each environment directly through its endpoint URL. On the *Environments* screen, an icon next to the application shows that it's used in a DNS route. Hover over the icon to see the route name.

## View DNS route details

Select a route name to open the *DNS Route Details* screen. It has the following tabs:

- **Overview** — the route's DNS name, application, routing policy, environments, status, protocol, and health, plus the DNS route URL, status, health, and uptime for each target environment.
- **Alerts**
- **Events**
- **Visualize** — a diagram of the route that shows how traffic flows from the DNS name through the application and endpoint to each environment, with the share of traffic each environment receives. Use **Layout** to switch between **Left - Right** and **Top - Bottom**, and **Edges** to switch between **Curved** and **Step**.

![The Visualize tab of a failover route, with 100% of traffic going to the primary environment and 0% to the secondary](images/dns-route-visualize-failover.png)

## Manage DNS routes

Open the **Options** (**...**) menu on a route group to:

- **Edit** the route group's settings.
- **Enable** or **Disable** routing traffic for the group.
- **Delete** the route group.

Each environment row inside a route group also has an **Options** (**...**) menu with **Disable** or **Enable**. If you have access to only some of a route's environments, the group-level option is disabled; manage the individual environment endpoints instead.

You can also perform bulk actions on several routes at once. Switch the *DNS Routes* screen to list view, select the checkboxes of the routes you want to change, then select the selected count in the header to open the bulk actions menu. Choose **Enable DNS routes**, **Disable DNS routes**, or **Delete DNS routes**. Deleting routes requires a typed confirmation and cannot be undone.

### Take an environment offline

Before you patch or upgrade an environment, disable it in the route so that it doesn't receive traffic.

1. Expand the route group.
2. Open the **Options** (**...**) menu on the environment's row and select **Disable**.
3. In the *Disable DNS Route* dialog, select **Disable**.

It can take up to 20 minutes to disable the environment. In a failover route, when you disable the primary environment, all traffic goes to the secondary environment. When the environment is back online, open the **Options** (**...**) menu on its row and select **Enable**.

### Switch the primary and secondary environments

In a failover route, you can switch which environment is primary while both environments are active.

1. Open the **Options** (**...**) menu on the route group and select **Edit**.
2. Select **Next** to go to **Step 2: Configuration**.
3. Select the swap icon next to **Primary Environment** and **Secondary Environment**.
4. Complete the remaining steps to save the route.

## Next steps

After reading this guide, you can create a DNS route and manage its endpoints. To learn more about application endpoints, see [application endpoints](../environments/applications/endpoints-overview.md).

