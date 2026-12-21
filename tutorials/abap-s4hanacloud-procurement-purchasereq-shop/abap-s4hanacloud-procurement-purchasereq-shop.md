---
parser: v2
auto_validation: true
primary_tag: software-product-function>sap-s-4hana-cloud--abap-environment
tags:  [ tutorial>beginner,software-product-function>sap-s-4hana-cloud--abap-environment, programming-tool>abap-development, programming-tool>abap-extensibility]
time: 25
author_name: Merve Temel
author_profile: https://github.com/mervey45
---
 
# Create a Shopping Cart Business Object

<!-- description --> Create a shopping cart business object with SAP S/4HANA Cloud Public Edition or SAP S/4HANA.

## Prerequisites  

- This tutorial can be used in the SAP S/4HANA Cloud Public Edition. This tutorial can also be used in both SAP S/4HANA Cloud Private Edition system and SAP S/4HANA system with at least release 2023 FPS03. We suggest using a [Fully-Activated Appliance](https://help.sap.com/docs/sap-cloud-appliance-library/documentation/documentation) in SAP Cloud Appliance Library for an easy start without the need for system setup.
- For SAP S/4HANA, create developer user with full development authorization
- You have installed the latest [ABAP Development Tools for Eclipse (ADT)](abap-install-adt).
- Use the starter development tenant in SAP S/4HANA Cloud Public Edition for the tutorial to have necessary sample data in place.
- Business role `SAP_BR_PURCHASER` needs to be assigned to your business user.
- If the CAL instance is not used, set it up for developer extensibility to get the `ZLOCAL` package.
- Create a software component for local cloud-ready development with `ZLOCAL`.
- Create a structure package with `ZLOCAL`.
- You are already logged into SAP S/4HANA Cloud Public Edition or SAP S/4HANA. If not, please complete the [login tutorial](abap-s4hanacloud-login).

## You will learn  

- How to create an ABAP package
- How to create a database table
- How to create transactional UI services
- How to enhance the behavior definition of a data model
- How to publish a service binding
- How to run the SAP Fiori Elements preview

## Intro

In this tutorial, wherever ### appears, use a number (e.g. 000). This tutorial is done with the placeholder 000.

---

### Create an ABAP package

**Note:** If the CAL instance is not used, set it up for developer extensibility to get the `ZLOCAL` package.

- Create a software component for local cloud-ready development with `ZLOCAL`.
- Create a structure package with `ZLOCAL`.

  1. Select **ZLOCAL** > **New** > **ABAP Package**.

      ![package](packagenew.png)

  2. Create new **ABAP package**:
       - Name: **`Z_PURCHASE_REQ_###`**
       - Description: `Package ###`
       - Activate **Add to favorite packages**

      ![package](packagenew2.png)

       Choose **Next**.

  3. Choose **Next**.

      ![package](packagenew3.png)

  4. Create a new transport request:
      - Request description: `TR12345`

      ![package](packagenew4.png)

       Choose **Finish**.

### Create a database table

  1. Open the context menu of your package `Z_PURCHASE_REQ_###` and select **New** > **Other ABAP Repository Object**.

      ![table](databasenew.png)

  2. Search for **Database Table**, select it and choose **Next**.

      ![table](databasenew2.png)

  3. Create a new database table:
     - Name: `ZASHOPCART_###`
     - Description: `Shopping cart table`

      ![table](databasenew3.png)

       Choose **Next**.

  4. Choose **Finish**.

      ![table](databasenew4.png)

  5. Replace your code with the following:

   ```ABAP
   @EndUserText.label : 'Shopping cart table'
   @AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
   @AbapCatalog.tableCategory : #TRANSPARENT
   @AbapCatalog.deliveryClass : #A
   @AbapCatalog.dataMaintenance : #RESTRICTED
   define table zashopcart_### {
   key client            : abap.clnt not null;
   key order_uuid        : sysuuid_x16 not null;
   order_id              : abap.numc(8) not null;
   ordered_item          : abap.char(40) not null;
   @Semantics.amount.currencyCode : 'zashopcart_###.currency'
   price                 : abap.curr(11,2);
   @Semantics.amount.currencyCode : 'zashopcart_###.currency'
   total_price           : abap.curr(11,2);
   currency              : abap.cuky;
   order_quantity        : abap.numc(4);
   delivery_date         : abap.dats;
   overall_status        : abap.char(30);
   notes                 : abap.string(256);
   created_by            : abp_creation_user;
   created_at            : abp_creation_tstmpl;
   last_changed_by       : abp_lastchange_user;
   last_changed_at       : abp_lastchange_tstmpl;
   local_last_changed_at : abp_locinst_lastchange_tstmpl;
   purchase_requisition  : abap.char(10);
   pr_creation_date      : abap.dats;
   }
   ```

   1. Save and activate.

### Generate transactional UI services

  1. Open the context menu of your database table `ZASHOPCART_###` and select **Generate ABAP Repository Objects**.

      ![cds](generator.png)

  2. Create a new ABAP repository object:
     - Generator: **ABAP RESTful Application Programming Model > OData UI Service**

      ![cds](generator2_new.png)

       Choose **Next**.

  3. Maintain the required information on the **Configure Generator** dialog to provide the name of your data model and to generate it.

     For this, navigate through the wizard tree **(Business Objects, Data Model, etc...)**, maintain the artifact names provided in the table below, and choose **Next**.

     Verify the maintained entries and press **Next >** to confirm. The needed artifacts will be generated.

     > **Note**:
     >  - Error Invalid XML format.   
     > If you receive an error message **Invalid XML format of the response**, this may be due to a bug in version 1.26 of ADT. An update of your ADT plugin to version 1.26.3 will fix this issue.
     > - If the generated artifact names differs from the ones below, we recommend adjusting them.

   | **RAP Layer**                          | **Artifacts**           | **Artifact Names**                                  |
   |----------------------------------------|-------------------------|-----------------------------------------------------|
   | **Business Object**                    |                         |                                                     |
   |                                        | **Data Model**          | Data Definition Name: **`ZR_SHOPCARTTP_###`**     |
   |                                        |                         | Alias Name: **`ShoppingCart`**                        |  
   |                                        | **Behavior**            | Implementation Class: **`ZBP_SHOPCARTTP_###`**    |
   |                                        |                         | Draft Table Name: **`ZDSHOPCART_###`**            |  
   | **Service Projection (BO Projection)** |                         | Name: **`ZC_SHOPCARTTP_###`**                     |
   | **Business Services**                  |                         |                                                     |
   |                                        | **Service Definition**  | Name: **`ZUI_SHOPCART_###`**                      |
   |                                        | **Service Binding**     | Name: **`ZUI_SHOPCART_O4_###`**                   |
   |                                        |                         | Binding Type: **`OData V4 - UI`**                   |

   ![cds](generator3.png)

   Choose **Next**.

  4. Choose **Finish**.

      ![cds](generator4.png)

### Enhance the behavior definition of the data model

In this tutorial example, the strict mode is `strict (2)`.
  
1. Open your behavior definition **`ZR_SHOPCARTTP_###`** to enhance it. Add the following read-only fields to your behavior definition:

   ```ABAP
   ,
   PurchaseRequisition,
   PrCreationDate,
   DeliveryDate;
   ```

   ![projection](bdef3x.png)

2. Check your behavior definition:

   ```ABAP
   managed implementation in class ZBP_SHOPCARTTP_### unique;
   strict ( 2 );
   with draft;

   define behavior for ZR_SHOPCARTTP_### alias ShoppingCart
   persistent table zashopcart_###
   draft table ZDSHOPCART_###
   etag master LocalLastChangedAt
   lock master total etag LastChangedAt
   authorization master( global )

   {
   field ( readonly )
      OrderUUID,
      CreatedAt,
      CreatedBy,
      LastChangedAt,
      LastChangedBy,
      LocalLastChangedAt,
      PurchaseRequisition,
      PrCreationDate,
      DeliveryDate;

   field ( numbering : managed )
      OrderUUID;

   create;
   update;
   delete;

   draft action Edit;
   draft action Activate;
   draft action Discard;
   draft action Resume;
   draft determine action Prepare;

   mapping for ZASHOPCART_###
   {
      OrderUUID = ORDER_UUID;
      OrderID = ORDER_ID;
      OrderedItem = ORDERED_ITEM;
      Price = PRICE;
      TotalPrice = TOTAL_PRICE;
      Currency = CURRENCY;
      OrderQuantity = ORDER_QUANTITY;
      DeliveryDate = DELIVERY_DATE;
      OverallStatus = OVERALL_STATUS;
      Notes = NOTES;
      CreatedBy = CREATED_BY;
      CreatedAt = CREATED_AT;
      LastChangedBy = LAST_CHANGED_BY;
      LastChangedAt = LAST_CHANGED_AT;
      LocalLastChangedAt = LOCAL_LAST_CHANGED_AT;
      PurchaseRequisition = PURCHASE_REQUISITION;
      PrCreationDate = PR_CREATION_DATE;
   } 
   }       
   ```

3. Save and activate.  

### Publish the service binding and run the SAP Fiori Elements preview

  1. Open your service binding **`ZUI_SHOPCART_O4_###`** and choose **Publish**.

     ![binding](generator5.png)

  2. Select **`ShoppingCart`** in your service binding and click **Preview** to open SAP Fiori Elements preview.

     ![preview](generator6.png)

### Test yourself
