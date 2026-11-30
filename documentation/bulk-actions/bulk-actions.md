---
keywords:
title: Bulk Actions
description: Learn how to select multiple records in Environment Operations Center lists and run an action on all of them at once, including environments, applications, users, integrations, reports, promotion pipelines, DNS routes, and data connectors.
---
# Bulk actions

Bulk actions let you select several records in a list and run one action on all of them at once, instead of opening each record's **Options** (**...**) menu. This guide explains how to select records, which bulk actions each list supports, and how Environment Operations Center confirms and reports the results.

## Select records

Lists that support bulk actions have a checkbox at the start of each row and a checkbox in the column header.

- Select the checkbox on a row to select that record.
- Select the header checkbox to select every record on the current page.

When at least one record is selected, the header shows the number of selected records, for example *1 environment*. Select the count to open the bulk actions menu. To clear the selection, select **Clear selection** from the menu.

The menu lists every bulk action for that list. An action is greyed out when your role doesn't permit it or when it doesn't apply to the selected records, for example **Stop all applications** when the applications are already offline. Bulk actions apply only to records in your tenant and in the environments you are allowed to manage. For details on roles, see [role-based permissions](../role-based-permission/role-based-permissions.md).

## Confirmation and results

Destructive bulk actions, such as deleting records, open a confirmation dialog that shows the number of records you are about to change. Type **DELETE** to confirm.

> [!warning] Bulk deletion cannot be undone. Check the selected count before you confirm.

Environment Operations Center processes each record separately and shows the progress of the run. When the run finishes, the results show which records succeeded, which were skipped, and which failed. A record is skipped when it can't be changed — for example, an integration that an alert still uses. Bulk actions are recorded on the *Events* tab of the *Admin* screen.

## Environments

On the *Environments* screen, select one or more environments, then select the selected count to open the menu. The menu contains:

- **Start all applications**
- **Stop all applications**
- **Restart all applications**
- **Delete environments**
- **Set lifecycle / expiration** — set or change when the selected [ephemeral environments](../environments/environment-overview/create-environments.md#ephemeral-environments) expire.
- **Clear selection**

![The bulk actions menu for selected environments](Media/21-bulk-environments.jpg)

## Applications

To select applications from several environments in one list, switch the *Environments* screen to **Application view** with the view toggle in the upper-right corner. Select one or more applications, then select the selected count to open the menu. The menu contains:

- **Start selected applications**
- **Stop selected applications**
- **Restart selected applications**
- **Delete selected applications** — requires a typed confirmation.
- **Apply schedule** — opens a drawer where you set the start and stop times and a timezone for every selected application. See [schedule start and stop](../environments/applications/stop-and-restart-application.md).
- **Clear selection**

![The bulk actions menu for selected applications in Application view](Media/21-bulk-applications.jpg)

## Users

On the *Users* tab of the *Admin* screen, select one or more users to open the menu. The menu contains:

- **Activate selected users**
- **Deactivate selected users**
- **Delete selected users**

Activating or deactivating a user changes the user's account status in every tenant the user can access. For details on managing individual users, see [edit a user](../admin/user-management/edit-user.md) and [delete a user](../admin/user-management/delete-user.md).

## Integrations

On the *Integration* tab of the *Admin* screen, select alert or log integrations, then select **Delete selected integrations**. Integrations that alerts, applications, or tenants still use are skipped and listed in the results. See [manage integrations](../admin/integrations/manage-integrations.md).

## Reports

On the *Reports* screen, select one or more reports to **Pause reports**, **Resume reports**, or **Delete reports**. The results list queued, skipped, and failed reports separately. See the [reporting overview](../reporting/reporting-overview.md).

## Promotion pipelines

On the *Promotion Pipelines* screen, select one or more pipelines, then select **Delete promotion pipelines**. Pipelines you can't delete are skipped and listed in the results. See [configuration promotion](../promotion-pipelines/configuration-promotion.md).

## DNS routes

When DNS routes are enabled for your tenant, switch the *DNS Routes* screen to list view, then select one or more routes to **Enable DNS routes**, **Disable DNS routes**, or **Delete DNS routes**. See [DNS routes](../dns-routes/dns-routes.md).

## Secure data connectors

On the *Secure Data Connectors* screen, select connector groups in **Groups** view or individual connectors in **Data connectors** view, then delete them. Groups and connectors that are still in use are skipped and listed in the results. See [manage data connectors](../secure-data-connector/configure-sdc-service.md#manage-data-connectors).

## Next steps

After reading this guide, you can select multiple records and run bulk actions on them. To learn more about the *Environments* screen, see the [environments overview](../environments/environment-overview/environments.md).
