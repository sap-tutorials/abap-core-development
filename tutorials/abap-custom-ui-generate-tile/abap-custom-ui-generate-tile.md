---
parser: v2
auto_validation: true
primary_tag: programming-tool>abap-extensibility
tags: [  tutorial>beginner, tutorial>license, programming-tool>abap-development, programming-tool>abap-extensibility ]
time: 15
author_name: Peter Persiel
author_profile: https://github.com/peterpersiel
---
<!-- DONE with BGO/100 -->
# Add a Custom UI Application Tile to SAP Fiori Launchpad

<!-- description -->Extend a business catalog with a custom UI application.

## You will learn

- How to make the custom UI visible as an application tile in SAP Fiori launchpad

## Prerequisites

- **Authorizations:** Your user needs a business role with business catalogs `Extensibility - Custom Business Objects` (ID: `SAP_CORE_BC_EXT_CBO`) and `Extensibility - Custom Catalog Extensions` (ID: `SAP_CORE_BC_EXT_CCE`) in your SAP S/4HANA Cloud Public Edition system.

## Additional Information

- Since application availability in the SAP Fiori launchpad and its authorization are controlled through business catalogs, you'll learn how to extend an existing catalog to include your newly created app.
- Tutorial last checked for feasibility with SAP S/4HANA Cloud Public Edition Release 2608.

---

### Open custom catalog extensions

Start typing `Custom Catalog Extensions` in the SAP Fiori launchpad. Search and open the app from the results.

![Custom Business Objects application from search results](FLP_search_resultCCE.png)

### Find and select the application

Search for your application and open it.

The ID of your application is the combination of the name that you gave when deploying it from SAP Business Application Studio to SAP S/4HANA Cloud Public Edition, including the prefix `YY1_` plus the suffix `_UI5R`. It is of type `Custom UI5 App`.  

![Select application for Custom Catalog Extension](CCE_selectApp.png)

### Extend the business catalog

Choose **Add** to start extending the business catalog that the new app shall be part of.

![Add new Custom Catalog Extension](CCE_add.png)

In the opening value help, narrow down the result list by searching for `Custom Business`, select the catalog with role ID `SAP_CORE_BC_EXT_CBO` and choose **OK**.

![Value Help for adding Custom Catalog Extension](CCE_addValueHelp.png)

> You could also choose another catalog, but be aware that your user must have a business role containing that catalog to be able to access the created application.

**Select** the just-added catalog and **Publish** it.

![Publishing Custom Catalog Extension](CCE_publish.png)

This step takes some minutes. The screen refreshes automatically, and once the status switches from unpublished to published, you can close this application's window and proceed.

### Open custom UI app

Start typing `Manage Bonus Plans` in the SAP Fiori launchpad. Search and open the app from the results.

![Manage Bonus Plans application from search results](FLP_search_resultBonusPlans.png)

The list screen will open. By default, a list screen does not show the existing list entries, so you have to choose **Go** to get these.

![Load list of Bonus Plans](s4_BonusplanApp_List_pressGoButton.png)

To get into the details screen of a bonus plan, you can click its entry in the list.

![Open Custom App's tile](s4_BonusplanApp_List_pressListEntry.png)

### Test yourself
