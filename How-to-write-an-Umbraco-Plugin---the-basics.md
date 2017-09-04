The Umbraco Audit Viewer is a simple plugin that thought me how ~bad~ to customise umbraco
by adding a completely modular section in the backend.

This plugin is based on a few pieces that put together provide a truly modular experience:
1. [Add a Umbraco "application"](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/EventHandlers/AddApplication.cs). This is a section in the backend.

![Applicatrion](https://user-images.githubusercontent.com/1428893/30029949-34ee06ba-9183-11e7-9982-e9cce76769d7.png)

2. Create a [tree controller](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/Controllers/AuditTreeController.cs)

![Tree](https://user-images.githubusercontent.com/1428893/30029992-58903a20-9183-11e7-8d8d-806b2bc1dfb5.png)

3. Add a [dashboard](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/Migrations/AddSummaryDashboardToConfig.cs) element to display by default for this application

![dashboard](https://user-images.githubusercontent.com/1428893/30030022-6dbe71dc-9183-11e7-9859-4658d8b52f28.png)

4. Add an angular view, an [angular controller](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/App_Plugins/Audit/Audit.controller.js) and [resource provider](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/App_Plugins/Audit/Audit.resource.js), and a [controller](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/Controllers/AuditController.cs) to provide data to this view. [Add the path to the controller to js](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/EventHandlers/AddJavascriptServerVariables.cs)

![view](https://user-images.githubusercontent.com/1428893/30030143-d8a0fd26-9183-11e7-9181-2f7a6ca1b3ed.png)

5. Configure a [package.manifest](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/App_Plugins/Audit/package.manifest) file to tell umbraco what js and css to load in the backend.

6. Provide [translations](https://github.com/StefanoChiodino/umbraco-audit-viewer/tree/master/src/UmbracoAuditViewer/App_Plugins/Audit/lang). This is necessary even if you don't want multilingual support as is the only way some elements are bound on the page.

7. [Allow the new application for admins by default](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/Migrations/AddAllowedSectionToAdmins.cs)

8. Handle [migration/installation](https://github.com/StefanoChiodino/umbraco-audit-viewer/blob/master/src/UmbracoAuditViewer/EventHandlers/Installer.cs).