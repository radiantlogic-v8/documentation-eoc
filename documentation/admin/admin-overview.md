---
keywords:
title: Admin Overview
description: Learn more about the administrative functions that can be performed in the Environment Operations Center. This includes how you can access tabs to manage your account settings, Environment Operation Center users, environment alerts and integrations, and monitor cluster health.
---
# Admin Overview

This guide provides an overview of the *Admin* home screen and its features. From the *Admin* screen, you can access tabs to manage your account settings, Environment Operation Center users, environment alerts and integrations, and monitor cluster health.

All Environment Operations Center users can access the *Admin* screen, but view and edit permissions differ depending on a user's assigned role. For details on role-based permissions, see the [role-based permissions](../role-based-permission/role-based-permissions.md) guide.

## Getting started

To navigate to the *Admin* screen, select **Admin** (![image description](images/icon-admin.png)) located at the bottom of the left navigation.

## Top navigation

A navigation bar is located at the top of the *Admin* home screen and is visible from all tabs in the *Admin* view. The top navigation allows you to access several account and user management tools through the following tabs:

- Users
- Roles
- Integration
- Events
- Tasks
- Alerts
- Settings

### Users

The *Users* tab allows you to manage all users within your Environment Operation Center instance. From here you can view a user's name, role, email address, status, last login time, and MFA status. Use the **filters** control to narrow the list, and select **New User** to add a user.

You can also perform bulk actions on several users at once. Select their checkboxes, then select the selected count in the header to open the bulk actions menu and choose **Activate selected users**, **Deactivate selected users**, or **Delete selected users**. Activating or deactivating a user changes the user's account status in every tenant the user can access.

For details on managing Environment Operation Center users, including their roles and permissions, see the [user management](user-management/create-user.md) guide.

### Roles

The *Roles* tab lets you create and manage roles and their permissions. The list shows each role's name, description, type, members, and when it was created and last updated. Select **New Role** to create a custom role, and use the **filters** control to narrow the list.

Environment Operations Center includes six default roles: **Tenant Admin**, **Tenant Admin Read-Only**, **Tenant User**, **Environment Creator**, **Environment Admin**, and **Environment User**. For what each default role can do, see [role-based permissions](../role-based-permission/role-based-permissions.md).

### Integration

From the *Integrations* page you can manage your connections to external applications to send alerts and logs from Environment Operations Center. The *Integration* tab displays the integration "Name", indicating the integration's purpose, and the "Integration", indicating the external application the integration is connected to.

Use the **View** toggle to switch between **Alerts** integrations and **Log** integrations, then select **New Integration** to add one.

You can also delete several integrations at once. Select the checkboxes of the alert or log integrations, then select **Delete selected integrations**. Integrations that alerts, applications, or tenants still use are skipped and listed in the results.

For details on managing integrations, see the [managing integrations](integrations/manage-integrations.md) guide.

### Events

The *Events* page provides an overview of all create, update, and delete activities performed for all environments. Each entry lists the status of the activity, the action, a description, the type of object the activity applied to, the user who performed it, and the start and end times.

Use the **View** toggle to switch between the **Activity log** and the **Audit** view. Select one or more of the user avatars next to the search bar to show only the activities performed by those users, and use the **filters** control to narrow the list further.

![The Events page in the Activity log view](images/18-events-tab.png)

#### Authentication 

Audit events display the authentication method each user used to sign in — GitHub, Microsoft, Google, local, or an external provider such as Okta. The same account can show different methods across events, depending on how the user signed in each time.

![Audit events showing the authentication method for each sign-in](images/14-audit-authmethod.png)

### Tasks

From the *Tasks* page, you can view information on the following EOC tasks.

- Create application
- Delete application
- Restart application
- Scale application
- Start application
- Stop application
- Update application
- Create backup
- Update backup settings
- Create environment
- Delete environment
- Enable endpoint
- Disable endpoint

Information on these tasks includes the environment and application the task was performed on, the task's start and end times, and the task's status. The search bar in the upper-left corner allows you to display tasks for specified environments, and the user avatars next to it let you show only the tasks started by specific users. 

Clicking the arrow next to the task name reveals all actions related to the task and the status of each action.

#### Filter tasks 

You can filter tasks by application type or task status. To see only the filtered tasks, click the filter icon in the top-right corner of the screen and choose your desired filters.

#### Actions related to a task 

Additionally, you can also perform the following actions on a task:
* **Rerun** a failed or timed-out task.
* **Cancel** a stuck task that is in a pending state. Prior to using this feature, review logs of the task. If you notice that the task has timed out or has encountered an issue, you can use this feature to cancel the task.
* **View Logs** of a task, from the task's **Options** (**...**) menu.

![image description](images/rerunandlogs.png)

### Alerts

The *Alerts* tab lists the global alerts for your tenant. Global alerts let you build any type of alert from one place: within an application you see only that application's metrics, while in the global alerts view you see all metrics across every application. Select **New Alert** to create one. For details on building and managing alerts, see the [alert management](../environments/applications/alerting/alert-management-overview.md) guide.

### Settings

The **Settings** page lets you configure release channels, update checks, authentication providers, the announcement banner, and scheduled maintenance. It has the following sections: **Release Channel Settings**, **Authentication**, **Announcement Banner Settings**, and **Scheduled Maintenance Settings**. Select **Save** to apply your changes, or **Cancel** to discard them.

#### Release channels

The release channels available to a tenant are controlled at the super-admin level — for example, official, nightly, release candidate, development, beta, and observability. A tenant sees only the release channels assigned to it, and changing the assignment changes what the tenant admin sees.

![Release channels assigned to a tenant at the super-admin level](images/17-release-channels.jpg)

Select **Check for updates** next to **Manual update** to check for new versions on demand. The time of the last check appears next to the button.

#### Authentication

The *Authentication* section of the *Settings* page lists all authentication providers along with their provider name, discovery URL, and status. To add an authentication provider, select **New Provider**. This is also where you configure an OIDC provider and enable multi-factor authentication.

#### Announcement banner

Use **Announcement Banner Settings** to show a banner message to users. The **Status** shows whether the banner is active. Select **Configure Banner** to set up the banner.

#### Scheduled maintenance

Use **Scheduled Maintenance Settings** to manage maintenance schedules. Select **View Schedules** to see the schedules, select **Check for updates** next to **Manual update** to check for updates on demand, and select the integrations to notify from the **Notifications** dropdown.

#### Moved to the super-admin level

- **Retention policy.** Previously configurable by tenant admins, the retention policy is now a super-admin setting. It removes records older than one year, including tasks, events, and alerts. It may be made available to tenants again on request.
- **Version management.** Disabled for tenant admins. Minimum and maximum versions are assigned on the tenant itself.

![Retention policy settings](images/17-retention-policy.jpg)

## Next steps

After reading this guide you should be able to navigate the *Admin* home screen and understand its main features including the top navigation. For details on updating your account settings, review the [account settings](../getting-started/account-settings/update-account.md) guide. To learn how to create a new user, review the [create a new user](user-management/create-user.md) guide.

