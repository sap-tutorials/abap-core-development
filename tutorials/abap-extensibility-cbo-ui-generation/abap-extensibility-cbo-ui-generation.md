---
parser: v2
primary_tag: programming-tool>abap-extensibility
tags: [ tutorial>beginner, tutorial>license, programming-tool>abap-extensibility, topic>cloud, software-product>sap-s-4hana-cloud ]
auto_validation: true
time: 15
author_name: Peter Persiel
author_profile: https://github.com/peterpersiel
---
<!--DONE with BGO/100 -->
# Generate the UI for a Custom Business Object and Grant Access

<!-- description -->Generate an own application based on a custom business object and grant access with a custom catalog extension.

## You will learn

- How to generate a user interface (UI) for the custom business object created in preceding tutorial
- How to expose that UI as a running application with the use of custom catalog extensions so that you can create, update, and delete custom business object entities

## Prerequisites  

- **Authorizations:** Your user needs a business role with business catalogs `Extensibility - Custom Business Objects` (ID: `SAP_CORE_BC_EXT_CBO`) and `Extensibility - Custom Catalog Extensions` (ID: `SAP_CORE_BC_EXT_CCE`) in your SAP S/4HANA Cloud Public Edition system

## Additional Info

- **UI Generation** and **UI Adaptation** are in-app extensibility features executed entirely within an SAP S/4HANA Cloud Public Edition system. They provide a streamlined set of capabilities. If you need the full SAPUI5 feature set, develop your UI in SAP Business Application Studio (see tutorial group [Create an SAP Fiori App and Deploy it to SAP S/4HANA Cloud](group-create-an-sap-fiori-app-and-deploy-it-to-sap-s-4hana-cloud)) and deploy it as a **Custom UI**. 
- **Note**: when building a Custom UI for a Custom Business Object, deselect the UI Generation option in the CBO — otherwise label texts may not be populated automatically.
- Tutorial last checked for feasibility with SAP S/4HANA Cloud Public Edition Release 2608

## Our Example

An example spanning several tutorials will show extensibility along custom Bonus Management applications.

In the first parts a manager wants to define a business object "Bonus Plan" for employees. A Bonus Plan is used to save employee specific rules for bonus entitlement.

---

### Generate UI

Start typing **Custom Business Objects** in the SAP Fiori launchpad, search and open the app from the results.

![Custom Business Objects application from search results](FLP_search_resultCBO.png)

**Search** for the custom business object "Bonus Plan" and **Select** its list item in the search result list and execute the **Edit Draft** action.

![Open Custom Business Object from list](CBO_openFromList_decorated.png)

Check the two boxes for **User Interface** and **Back End Service**.

![Check UI and Service Generation](CBO_checkUiAndServiceGeneration.png)

**Publish** the business object to trigger the generation of the UI (List Report Floorplan) and OData service.

### Grant Access to Application

Now you grant access to the generated UI by assigning it to a business catalog. Make sure you are not in edit mode which is the case just after publishing. From the business pbject's overview, go to the **Custom Catalog Extension** application by selecting the **Maintain Catalogs** link.

![Maintain Custom Catalog Extension](CBO_maintainCCE.png)

A new window will open.

Choose **Add** to start extending the business catalog that the new app shall be part of.

![Add new Custom Catalog Extension](CCE_add.png)

In the opening value help, narrow down the result list by searching for `Custom Business`, select the catalog with the role ID `SAP_CORE_BC_EXT_CBO` and choose **OK**.

![Value Help for adding Custom Catalog Extension](CCE_addValueHelp.png)

>You could also choose another catalog, but be aware that your user must have a business role containing that catalog to be able to access the created application.

**Select** the added catalog and **Publish** it.

![Publishing Custom Catalog Extension](CCE_publish.png)

This step takes some minutes, the screen refreshes automatically and once the status switches from unpublished to published, you can close this application's window and proceed.

### Test the Bonus Plan application

Refresh the browser window, start typing `Bonus Plans` in the SAP Fiori launchpad search and open the app from the results.

![Bonus Plans application from search results](FLP_search_resultBonusPlans.png)

**Create** an object.

![Creating a Bonus Plan](UI_Test_createBonusPlan.png)

**Enter** the following data

| Field                        | Value         |
| :--------------------------- | :-------------|
| ID                           | 1             |
| Validity Start Date          | 01/01/2017    |
| Validity End Date            | 12/31/2017    |
| Target Amount                | 1000.00 EUR   |
| Low Bonus Assignment Factor  | 1             |
| High Bonus Assignment Factor | 3             |
| Employee ID                  | <any>         |

Employee ID <any> shall be the one of a sales person that created sales orders with a net amount of more than 3000.00 EUR in 2017 and that are completed.

**Create** the bonus Plan. You can return from Bonus Plan object page to list report, where you can see one entry in the list of bonus plans now.

### Test yourself
