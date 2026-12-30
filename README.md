<div align="center">

<h1>servicesMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>Track service dependencies and SLA performance in Zabbix.</strong><br>
Build a service hierarchy with the wizard, investigate a problem in the tree and compare availability on a dashboard.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.0.0">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> ·
<a href="#examples"><strong>Examples</strong></a> ·
<a href="#install"><strong>Install</strong></a> ·
<a href="#pro"><strong>PRO</strong></a> ·
<a href="https://portal.initmax.com/catalog/zabbix-servicesmax">Portal</a> ·
<a href="https://www.initmax.com/wiki/servicesmax/">Docs</a>
</p>

<img src="./.readme/screen/02-service.png" width="880" alt="Card payments, the active problem and its weekly availability target in servicesMAX">
</div>

## Why servicesMAX

A checkout outage can start in a payment service or one of its dependencies. Select the affected service to see its parents, child services, active problems and SLA history. The same service details are also available on the dashboard.

## What you can build

<table>
<tr>
<td width="50%"><b>Service hierarchy</b><br>Connect the store, checkout and payment services. Follow a dependency from a service to the underlying problem.</td>
<td width="50%"><b>Service wizard</b><br>Choose problem tags, calculate status from child services or create a group that stays OK.</td>
</tr>
<tr>
<td><b>SLA reporting</b><br>Link an existing agreement or define a target and reporting period when creating a service.</td>
<td><b>Availability review</b><br>Check the remaining error budget and inspect excluded downtime.</td>
</tr>
<tr>
<td><b>Tree widget</b><br>Put selected services on a dashboard and open details without entering edit mode.</td>
<td><b>Timeline widget</b><br>Compare reporting periods for several service and SLA pairs side by side.</td>
</tr>
</table>

## Examples

These examples use a sample online store on Zabbix 8.0.

<table>
<tr>
<td width="50%" valign="top"><img src="./.readme/screen/01-overview.png" alt="Online store service tree"><br><small><b>Tree</b> - filter services and fit the hierarchy to the screen.</small></td>
<td width="50%" valign="top"><img src="./.readme/screen/03-wizard.png" alt="Service wizard choices"><br><small><b>Wizard</b> - choose how the service gets its status.</small></td>
</tr>
<tr>
<td valign="top"><img src="./.readme/screen/04-dashboard.png" alt="Tree and Timeline on the same dashboard"><br><small><b>Dashboard</b> - follow current dependencies and historical availability.</small></td>
<td valign="top"><img src="./.readme/screen/05-details.png" alt="Service details with tags and SLA"><br><small><b>Details</b> - open a service directly from a widget.</small></td>
</tr>
</table>

## Configuration

Open **Services → servicesMAX** to start the wizard. Your Zabbix role determines which services you can see and edit. Super administrators can change colours and error budget thresholds in **Administration → servicesMAX configuration**.

<img src="./.readme/screen/06-settings.png" width="440" alt="Status colour and error budget settings">

## Install

Use the [guided installer on the initMAX Portal](https://portal.initmax.com/catalog/zabbix-servicesmax#how-to-install) on each Zabbix frontend. One PRO package contains the module and both widgets. For an offline ZIP installation, use the included INSTALL.md to choose the correct directories for your frontend.

In **Administration → General → Modules**, scan the directory if needed. Enable **servicesMAX** first, then **servicesMAX Tree** and **servicesMAX Timeline**. Add the widgets from the dashboard editor.

### Reading a large service tree

Use **Reduce spacing between services** to bring cards closer together while keeping their status and SLA history. Healthy services show OK beside the name. A problem keeps a separate line with its cause. Use **A−** and **A+** to adjust the text in four steps, or **Compact view** for names only. **Fit to content** centres the tree below the toolbar.

The Services page remembers your choices in your Zabbix profile. Toolbar changes on the Tree dashboard widget last for the current widget session and survive data refreshes.

## PRO

One lifetime licence covers the complete product.

| Feature | PRO |
| --- | :---: |
| Service dependencies, filters, problem details and import or export | ✅ |
| Service creation wizard and SLA configuration | ✅ |
| Light and dark theme colours and error budget thresholds | ✅ |
| Tree dashboard widget with zoom and problem details | ✅ |
| Timeline dashboard widget with SLA history | ✅ |
| Localised into all 27 Zabbix display languages | ✅ |
| High availability ready | ✅ |
| Licence | [Commercial](./LICENSE-PRO.md) |

## Requirements

- Zabbix 6.0, 6.2, 6.4, 7.0, 7.2, 7.4, 8.0 with a PHP version supported by that frontend.
- Linux frontend with a DEB or RPM package manager, or manual installation from the ZIP archive.
- Each user sees the language selected in their Zabbix profile.
- For high availability, install the same package version on every frontend using the shared Zabbix database.

## Support &amp; links

[Documentation](https://www.initmax.com/wiki/servicesmax/) · [Product](https://www.initmax.com/product/servicesmax/) · [Portal](https://portal.initmax.com/catalog/zabbix-servicesmax) · [Support](mailto:support@initmax.com)

PRO [commercial licence](./LICENSE-PRO.md) · © 2021-2026 initMAX s.r.o.
