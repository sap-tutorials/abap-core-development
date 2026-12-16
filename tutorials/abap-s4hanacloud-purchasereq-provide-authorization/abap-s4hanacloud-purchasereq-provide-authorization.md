---
auto_validation: true
time: 25
tags: [ tutorial>intermediate, software-product>sap-s-4hana, programming-tool>abap-development, programming-tool>abap-extensibility]
primary_tag: programming-tool>abap-extensibility
author_name: Matthäus Schüle
author_profile: https://github.com/MatthaeusSchuele
parser: v2
---

# Provide Authorizations to Users for Non-Released Authorization Objects Checked by the "Create Purchase Requisition" Function Module
<!-- description --> Learn how to provide a user with authorizations for your wrapper-enhanced RAP BO for both CHECK and DO NOT CHECK options.  

## Prerequisites
 - [You have completed the previous tutorial in this group](abap-s4hanacloud-purchasereq-integrate-wrapper) and integrated your wrapper in your RAP BO.
 - You will be using the same user with full development authorization you used in the previous tutorial of this group. Throughout the tutorial, we will refer to this user as 'developer user' or 'user with unrestricted access' to distinguish it from other users we will create as part of the tutorial.

## You will learn
- How to find out the needed authorization objects for a given BAPI
- How to handle authorizations via an authorization default variant for the check authorization use case
- How to suppress all authorization checks in the disable authorization check use case

## Intro
>Throughout this tutorial, wherever `###` appears, use a number (e.g. `000`). This tutorial is done with the placeholder `000`.

>In the previous tutorials of this group, we used a user with full development authorization to be able to develop the RAP BO and the wrapper. Given the unrestricted access that this user has, we did not have to worry about providing authorizations so far. In this tutorial we want to test two different authorization scenarios: the case in which we want authorizations to be checked upon the creation of a purchase requisition (so that only authorized users can perform this action), and the case in which we do not want any authorization check to be performed.

>In a realistic scenario, the next step would be to develop a UI for your application, deploy it to your system, and maintain all the needed objects (i.e.: business catalogs, business roles, etc). However, in this tutorial we will follow a simplified approach and we will test the various authorization scenarios via the application preview available in ADT, without the need for UI development and deployment. For this reason, we need a user which is allowed to access the application preview via ADT: we create this user in the next step.

### Provide the user with restricted role for preview testing

In this tutorial, we want to test different authorization scenarios via the application preview, and therefore we need a user with restricted access. You will now create such a user, which we will refer to as 'shopping cart user'.

Log on to your SAP S/4HANA system via the back end, using your developer user credentials and create a new user (transaction `SU01`) with name `Z_USER_###`.

![Create user](create_user.png)

Now, you will need to create a role for this user to be able to access ADT and get the URL of any service binding preview.

Start transaction `PFCG` and create a new role as a copy of the `SAP_BC_ABAP_DEVELOPER_5` role template, according to [Set Up Developer Extensibility documentation](https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/31367ef6c3e947059e0d7c1cbfcaae93.html?version=LATEST). This role is required for the preview testing. Input the template role name and select the **Copy Role** icon:

![Create developer 5 role](create_dev_5_role.png)

 We suggest naming the role `ZAP_BC_ABAP_DEVELOPER_5_###`. Choose **Copy all**:

![Create developer 5 role - name](create_dev_5_role_2.png)

Open the newly created role in edit mode, navigate to the **Authorizations** tab and choose **Change Authorization Data**. Choose **Status** and confirm the pop-up to give the role full authorizations. Save it and select the **Generate** icon to generate the authorization profile (confirm the pop-up window).

![Create developer 5 role - authorizations](create_dev_5_role_3.png)

Then, go back, navigate to the **User** tab and add the `Z_USER_###`, save and choose **User Comparison** (select **Full Comparison** in the pop-up window):

![Create developer 5 role - user](create_dev_5_role_4.png)

This role allows the user to access ADT and get the URL of any service binding preview. However, the user still lacks access to the actual service binding (i.e., it cannot use the application preview). This will be addressed in the next step.

### Check authorization use case - test user access with restricted authorizations

For demonstration purposes and to keep this tutorial as modular as possible, you will now create a new service binding on which you will perform the authorizations tests: Connect to your system via ADT. For more information,see [Working with ABAP Projects](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/working-with-abap-projects). Navigate to the package `Z_PURCHASE_REQ_###` containing the RAP BO, right click on the Service Definition `ZUI_SHOPCART_###` and select **New Service Binding**, input the Name `ZUI_SHOPCART_WRAPPER_O4_###`and a Description, and choose the **Binding Type** = `OData V4 - UI`:

![Create service binding](create_service_binding_wrapper.png)

Choose **Next**, select a suitable transport request (or create a new one) and then choose **Finish**. Activate it. Publish the service binding (as shown in a [previous tutorial](abap-s4hanacloud-procurement-purchasereq-shop)).

We will now use the shopping cart user created in the previous step to test out different authorization scenarios. First of all, to be able to test our service binding, the shopping cart user must have access to it. Log on to your SAP S/4HANA system via the back end, using your developer user credentials, start transaction `PFCG` and create a new single role, with the name `ZR_SHOPCART_###`. On the **Menu** tab select **Transaction > Authorization Default**

![Create service binding role](create_service_role.png)

As **Authorization Default**, choose `SAP GATEWAY OData V4 Backend Service Group & Assignments` and input your service binding name then click on **Copy**:

![Create service binding role - 2](create_service_role_2.png)

Save the role. Then navigate to the **Authorizations** tab, choose **Change Authorization data** and select the **Generate** icon to generate the authorization profile. Add the `Z_USER_###` on the **User** tab, save the role, and then choose **User Comparison**.

With this role, your user can now access the service binding and use the application preview to create entries in your shopping cart. But it still lacks authorizations to create a purchase requisition. To test this, logon to ADT and open the service binding `ZUI_SHOPCART_WRAPPER_O4_###`, open the context menu of the **`ShoppingCart`** entity and select `Copy Fiori Elements App Preview URL` to copy the URL of the application preview.

![Open service binding](open_service_binding.png)

Open the URL in a new browser so you will be prompted to log in. Input the shopping cart user credentials:

![Open service binding - 2](open_service_binding_2.png)

The limited access of the shopping cart user allows it to access the service binding and create a new entry but it is not yet allowed to create a purchase requisition. You can test this out: Create a new entry and then choose **Create PR via BAPI in SAVE**. You will get an error message:

![Shopping cart user no authorization case](auth_case_0.png)

### Check the authorization use case - create an authorization default variant

In this authorization scenario, you want authorization checks to be performed when creating a purchase requisition in your application, so that only authorized users can perform that action.

In the case of released objects, you would add the released authorizations objects directly to the authorization defaults via transaction `SU22`. This is however not possible for unreleased authorization objects:

![Unreleased authorization objects cannot be added to su22](unreleased_auth_obj_su22.png)

The best practice in the case of unreleased authorization objects is to create an authorization default variant to hold the authorizations. You will now create such a variant for the wrapper service binding `ZUI_SHOPCART_WRAPPER_O4_###`.

Log on to the system via SAP GUI using the developer user credentials and start transaction `SU22`. In **Type of Application** select `SAP Gateway OData V4 Backend Service group and Assignments` and as **Object Name** input the service binding `ZUI_SHOPCART_WRAPPER_O4_###`. Then choose **Execute**:

![Open service binding](authorization_trace.png)

Open the service binding `ZUI_SHOPCART_WRAPPER_O4_###` in the edit mode: There should be no authorization objects except for `S_START`. Select the **Variant** icon to create a new variant:

![Create variant](create_variant_new.jpg)

Input the name `ZUI_SHOPCART_WRAPPER_O4_###_V` and a description, e.g. `Authorization Default Variant` for the default variant and then choose **Save**. You will be prompted to select a package: input the custom wrapper package `$Z_PURCHASE_REQ_CUST_WRAP_###` and save it:

![Create variant - 2](create_variant_2_new.png)

If required, select a suitable transport request (or create a new one) and confirm.

### Check the authorization use case - maintain authorization defaults for the wrapper in the default variant

You now want to find out the required authorizations for the `BAPI_PR_CREATE` wrapper that is used in the wrapper service binding, and add them to your default variant.

You can use various [authorization traces](https://help.sap.com/docs/ABAP_PLATFORM_NEW/c6e6d078ab99452db94ed7b3b7bbcccf/cac80adc77a440e0a855364a4267079f.html?version=LATEST) to find out the needed authorization objects for a given BAPI. For the scope of this tutorial, we will show the recommended approach using the system trace in the `SU22` transaction, but we suggest you familiarise yourself with all the various available traces.

In the `SU22` transaction, open the newly created authorization default variant. Switch to edit mode and then choose **Object > Add Object from System Trace > Local**:

![Activate trace](authorization_trace_2_new.png)

Input the username for which you want to activate the trace (in this case: your developer user) and click on **Activate Trace**:

![Activate trace - input user](authorization_trace_3.png)

Do NOT close this window.

From ADT, open the preview of the wrapper service binding `ZUI_SHOPCART_WRAPPER_O4_###` using the developer user credentials, create a new entry and create a purchase requisition by clicking on the `Create PR via BAPI in SAVE` button. The needed authorizations will be picked up by the active trace.

Go back to the `SU22` window you left open, choose **Deactivate Trace** and then choose **Evaluate**. Select all the authorization objects that the trace found and select the **Continue** icon. The needed authorizations will be added.

![Activate trace - add authorizations - 5](authorization_trace_5.png)

Save. Select all the newly added authorization objects and then choose **Trace**:

![Activate trace - add authorizations 6](authorization_trace_6_new.png)

Now choose **Evaluate Trace > System Trace (STAUTHTRACE) > Local**:

![Activate trace - add authorizations 7](authorization_trace_7.png)

Choose **Evaluate** and the needed field values will be displayed for the given selected authorization object. Select it and choose **Transfer**: The needed field values will be added.

![Activate trace - add authorizations 8](authorization_trace_8.png)

Repeat the process for all the non-released authorization objects and then select the **Continue** icon in the right bottom corner.

Save it. Now start transaction `SU24` and select `SAP Gateway OData V4 Backend Service Group and Assignments` from the dropdown menu of the **Type of Application** field. In the **Object Name** field, input your service binding name and choose **Execute**. Select the newly created variant, switch to edit mode, select the **SAP Data** icon, and then choose the **Copy SAP Data to SU24** icon on the **Maintenance Status for Authorization Objects** tab.

![Synchronized with SAP data](comparison_with_su24.png)

This will copy the authorization objects, but you still need to copy the authorization default values for each object. To do this, select the **Synchronize with SAP data**
 icon for all the authorization objects and then select the **Copy SAP Data to SU24** icon on the **Authorization Default Values** tab.

![Synchronized with SAP data - 2](comparison_with_su24_2.png)

Save it and select a suitable transport request (or create a new one if needed).

### Check authorization use case - add authorization default variant to the role

In the previous steps, you found out the needed authorization objects to create a purchase requisition via the `BAPI_PR_CREATE` wrapper, and you created a default variant for the service binding granting such authorizations. The last step is to add this default variant to the `ZR_SHOPCART_###` role. Any user with this role will then be able to create a purchase requisition.

Start transaction `PFCG`, and open the `ZR_SHOPCART_###` role. Switch to Edit mode and on the **Applications** tab, deselect the authorization default and select the default variant you created. Then choose **Save**:

![Create variant role - 4](create_variant_role_4.png)

On the **Authorizations** tab, choose **Change Authorization Data** and in the pop-up select all the options and choose **Full Authorization**. Then coose **Save**.

![Create variant role - 5](create_variant_role_5.png)

You will see that all the authorization objects are automatically added and all the field values are set. Save and then selecft the **Generate** icon to generate the authorization profile.

![Create variant role - 6](create_variant_role_6.png)

Now the shopping cart user has the role assigned, which contains the authorization default variant for the service binding, granting the necessary authorizations to create a purchase requisition via the BAPI wrapper.

You can test it: open the service binding using the shopping cart user credentials (we suggest opening it in incognito mode, so that you will be prompted to log in) and try to create a purchase requisition by choosing **Create PR via BAPI in SAVE**. It should work without errors:

![Shopping cart user create PR with variant](business_user_variant_test.png)

>After the `DO CHECK` use case test is successfully done, remove the `ZR_SHOPCART_###` roles from the `Z_USER_###` (this can be done in transaction `SU01`) so that the shopping cart user is returned to its limited access state, and ready to be used in the next use case.

### Disable the authorization check use case

In this authorization scenario, you have decided that you do not want that any of the authorizations required for the BAPI call are checked when creating a purchase requisition in your application. So, any user using the application should be able to create a purchase requisition, regardless of roles and authorizations. To achieve this, you can set the check indicator of the authorization objects to `DO NOT CHECK` in transaction `SU24`.

>You are setting the `DO NOT CHECK` indicator in the `SU24` transaction for two reasons: First, as shown before it is not possible to add unreleased authorization objects in the `SU22` transaction to applications with ABAP language version ABAP for Cloud Development, and second, it is not possible to set the `DO NOT CHECK` indicator in the `SU22` transaction for applications with ABAP language version ABAP for Cloud Development, as shown in the following image:

![Do not check option su22 not available](do_not_check_missing.png)

To keep this tutorial clear and modular, we will create a new service binding to test this scenario. This service binding exposes exactly the same service as the previous one. Log on to ADT using the developer user credentials and navigate to the package `Z_PURCHASE_REQ_###`. Open the context menu of the service definition `ZUI_SHOPCART_###` and select **New Service Binding**, input the name `ZUI_SHOPCART_WRP_NCK_O4_###` and a description, e.g. `Service binding for the disable authorization check use case` and select the binding type `OData V4 - UI`:

![Create Service Binding](create_service_binding.png)

Choose **Next**. Select an existing transport request (or create a new one if needed) and choose **Finish**. Activate it. Publish the service binding as shown in a [previous tutorial](abap-s4hanacloud-procurement-purchasereq-shop) of this series.

After the service binding has been published, logon to the back end of the system using the developer user credentials and, similar to what was done in a previous step, create a new role (we suggest naming the role `ZR_SHOPCART_NCK_###`) and add the newly created `ZUI_SHOPCART_WRP_NCK_O4_###` service binding defaults in the **Menu** tab to gain access to the service. Assign the `Z_USER_###` user to role (do not forget to generate the authorization profile and do the user comparison). The shopping cart user should now have only two roles: `ZAP_BC_ABAP_DEVELOPER_5_###` and `ZR_SHOPCART_NCK_###`:

![Remove role](remove_roles.png)

At the moment, the newly created service binding `ZUI_SHOPCART_WRP_NCK_O4_###` would still perform authorization checks when creating a purchase requisition. You can test this using the `Z_USER_###` role: Since this role does not have the required authorization, you will get an error when trying to create a purchase requisition from the service binding preview.

Now, we will modify the service binding so that no authorization check is performed. Start transaction `SU24` and open the `ZUI_SHOPCART_WRP_NCK_O4_###` service binding. Similar to what we`ve done in the previous step, for the check authorization use case, switch to the edit mode and add all the needed authorization objects.

>For the scope of this tutorial, you already found out the needed authorization objects in a previous step. You could also use the system trace directly from the `SU24` transaction to find the authorization objects that you need to add.

Then select all of them and choose **Check Indicator > Do Not Check**:

![Do not check option](do_not_check_option.png)

Save it. Now the service binding will not perform authorization checks for all the authorization objects with a `DO NOT CHECK` indicator. As a result, even users with limited access and no specific authorizations will be able to create a purchase requisition. You can test this with the `Z_USER_###` user:

![Shopping cart user creates PR with DO NOT CHECK option](business_user_do_not_check_option_test.png)

### Test yourself

---
