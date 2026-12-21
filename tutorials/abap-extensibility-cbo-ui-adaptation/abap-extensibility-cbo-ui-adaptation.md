---
parser: v2
auto_validation: true
primary_tag: programming-tool>abap-development
tags: [ tutorial>beginner, tutorial>license, programming-tool>abap-extensibility, enterprise-resource-planning>4hana-cloud, enterprise-resource-planning>4hana-cloud-public-edition ]
time: 10
author_name: Peter Persiel
author_profile: https://github.com/peterpersiel
testedWith:
  "SAP S/4HANA Cloud": "2608"
---
<!--DONE with BGO/100 -->
# Adapt the UI of a Business Object

<!-- description -->Adapt the UI of a business object inside SAP S/4HANA Cloud Public Edition, shown for the generated UI of a custom business object.

## You will learn  

- How to adapt a UI for all users in a system

## Prerequisites  

- **Authorizations:** Your user needs a business role with business catalogs `Extensibility - Custom Business Objects` (ID: `SAP_CORE_BC_EXT_CBO`) and `Extensibility - Key User Adaptation Customizing` (ID: `SAP_CORE_BC_EXT_FLX_CUS_PC`) in your SAP S/4HANA Cloud Public Edition system.

> In the preceding tutorials, you created a custom business object with a simple data structure and its persistence. Afterwards, you generated a UI for this business object and exposed it as an SAP Fiori launchpad application. As the generated UI only lists all fields of a business object node, adapting the UI might be necessary to improve usability.

> **UI Generation** (done in a previous tutorial) and **UI Adaptation** (shown in this tutorial) are so-called **In-App Extensibility** features, done completely inside an SAP S/4HANA Cloud system. They are key user features with limited possibilities. In contrast, a UI with the full SAPUI5 feature set can be developed with **SAP Business Application Studio** (see tutorial group [Create an SAP Fiori App and Deploy it to SAP S/4HANA Cloud](group-create-an-sap-fiori-app-and-deploy-it-to-sap-s-4hana-cloud)).

## Our Example

An example spanning several tutorials will show extensibility along custom Bonus Management applications. 

In the first parts, a manager wants to define a business objects Bonus Plan for employees. A Bonus Plan is used to save employee-specific rules for bonus entitlement.

---

### Open the UI to be adapted

Start typing `Bonus Plans` in the SAP Fiori launchpad search and open the app from the results.

![Bonus Plans application from search results](FLP_search_resultBonusPlans.png)

Choose **Go** to get the list of all bonus plans. Open a bonus plan's detail view by selecting its list item.

![Open Bonus Plan's detail view](UI_openBoDetails.png)

This is the screen that will be adapted.

![Bonus Plan's detail view before adaptation](UI_BoDetailsBeforeAdaptation.png)

### Switch to the adaptation mode

1. Open the user profile via the corresponding application's menu action.
2. Open the adaptation mode via **Adapt UI**.

![Open User Settings and Adapt UI](UI_userProfileAdaptUI.png)

> [!NOTE]
> If you're using Key User Adaptation for the first time, a message may appear introducing the general UI adaptation tour. You can start the tour by selecting **Yes** or by choosing **No** to take it later.

### Create a UI group

Editable UI elements can be recognized by getting a border when hovering over them.

![Editable UI element](UI_editableElement.png)

By opening the context menu, you get options to adapt the UI. As these options are partly type-dependent, you might need to find the right element first to get the option you need.

Hover over the **General Information** area until you see the border, then open the context menu via right-click.

![Create UI Group](UI_createGroup.png)

Choose **Create Group** and give it the title `Bonus Data`.

### Move UI elements

Editable fields can simply be dragged and dropped. Drag the **Validity Start Date** field.

![Movable UI Element](UI_movableElement.png)

Move it to the **Bonus Data** group.

![Drop dragged UI Element](UI_dropElement.png)

Repeat drag & drop into the **Bonus Data** group for the fields:

- **Validity End Date**
- **Target Amount**
- **Low Bonus Assignment Factor**
- **High Bonus Assignment Factor**
- **Low Bonus Percentage**
- **High Bonus Percentage**
- **Employee ID**
- **Employee Name**

### Apply UI changes

Lastly, make the UI adaptations available to all users in the system.

Choose the **Activate** button (wand icon).

![Activate UI changes](UI_activate.png)

In the opening dialog, give a name for the new version and choose **Confirm**.

![Give Version name during activation](UI_activateGiveVersionConfirm.png)

Select the **Publishing** button (truck icon) to make the last activated layout version available to all users in the system.

![Publish UI version](UI_publish.png)

Finally, exit adaptation mode (cross icon).

![Exit UI Adaptation mode](UI_exit.png)

### Test yourself
