---
auto_validation: true
time: 15
tags: [ tutorial>intermediate, software-product>sap-s-4hana, programming-tool>abap-development, programming-tool>abap-extensibility]
primary_tag: programming-tool>abap-extensibility
author_name: Matthäus Schüle
author_profile: https://github.com/MatthaeusSchuele
parser: v2
---

# Understand the Sample Scenario How to Mitigate a Missing Released SAP API
<!-- description --> Learn how the Clean Core Extensibility model works and how to mitigate a missing released SAP API via wrapping an unreleased SAP API.

## You will learn
- How the Clean Core Extensibility model works for SAP S/4HANA Cloud Private Edition and SAP S/4HANA
- The concept of how to mitigate missing released SAP APIs using a wrapper
- The sample business scenario that will be used to show how to mitigate missing released SAP APIs by wrapping a BAPI

### Understand the Clean Core Extensibility model for SAP S/4HANA Cloud Private Edition and SAP S/4HANA

Familiarize yourself with the clean core extensibility model by reading the [Clean Core Extensibility White Paper](https://www.sap.com/documents/2024/09/20aece06-d87e-0010-bca6-c68f7e60039b.html).

### Understand the concept of how to mitigate missing released SAP APIs in SAP S/4HANA Cloud Private Edition and SAP S/4HANA

Learn the concept of how to mitigate missing released SAP APIs by reading the official guidelines [ABAP Cloud API Enablement Guidelines for SAP S/4HANA Cloud Private Edition and SAP S/4HANA](https://www.sap.com/documents/2023/05/b0bd8ae6-747e-0010-bca6-c68f7e60039b.html).

### Understand the sample scenario used for the tutorial group

A user can launch the custom online shop application to order gadgets. When gadgets are ordered, a purchase requisition is automatically created in the SAP S/4HANA system.

In this scenario, you have a Shopping Cart RAP Business Object for an online shop application in ABAP for Cloud Development. You then want to be able to create purchase requisitions for the shopping cart entries. In an ideal case, this could be achieved by making use of a released API. In this tutorial group we show how to deal with the case in which no convenient released API is available to create purchase requisitions: you will find a suitable unreleased SAP API to use as an alternative to a released API, you will wrap it in a custom wrapper and then release the wrapper for consumption in ABAP for Cloud Development. You will then integrate this wrapper in your Shopping Cart RAP BO. As a final product, you will have a RAP BO in ABAP for Cloud Development that will consume the released wrapper to create purchase requisitions for your Shopping Cart RAP BO entries.

>This tutorial group follows the assumption that there is no suitable released API to create purchase requisitions, and we therefore need to find and wrap an unreleased API as a suitable alternative. Please be aware that we follow this assumption simply for illustrative purposes, as SAP does indeed provide a released API to create purchase requisitions (see [Integrate released purchase requisition API into Shopping Cart Business Object](abap-s4hanacloud-purchasereq-integrate-api)).

![Scenario overview](scenario_overview_new.png)

For productive use, you would develop your RAP BO in the productive package `ZCUSTOM_DEVELOPMENT` in your SAP S/4HANA system as suggested in the Developer Extensibility guidelines [Create Structure Package](https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/076bbbf3fe584439938b27f49daa6765.html?version=202210.000), and you would develop the wrapper in a dedicated package of software component `HOME`, for instance `ZAPI_DEVELOPMENT`. For the scope of this tutorial group, we will follow a simplified approach, and you will use local packages `ZLOCAL` and `$TMP` rather than productive packages.

### Verify technical requirements

The following requirements are needed for this tutorial group:

- In this tutorial series, it is assumed that your system is running at least on the SAP S/4HANA 2023 release with feature pack stack 3 installed. 
- [You are connected to your SAP S/4HANA system in the ABAP Development Tools for Eclipse (ADT)](abap-s4hanacloud-login).
- You have a user in the system with full development authorizations.
- You have set up developer extensibility as described in the official documentation [Set Up Developer Extensibility](https://help.sap.com/docs/ABAP_PLATFORM_NEW/b5670aaaa2364a29935f40b16499972d/31367ef6c3e947059e0d7c1cbfcaae93.html?version=202310.latest). In particular: the `ZLOCAL` structure package is available and you have set up an ABAP Test Cockpit check variant as described [in chapter 5.1.2](https://www.sap.com/documents/2022/10/52e0cd9b-497e-0010-bca6-c68f7e60039b.html) and installed [SAP Note 3565942](https://me.sap.com/notes/3565942) (we will refer to this as 'ATC Check Variant' throughout the tutorial group).
- Please read the following [ABAP Test Cockpit (ATC) recommendations](https://community.sap.com/t5/technology-blog-posts-by-sap/abap-test-cockpit-atc-recommendations-for-governance-of-clean-core-abap/ba-p/14186130) carefully and create a check variant for Clean Core Extensibility as described.

> We suggest following this tutorial group using a [Fully-Activated Appliance](https://help.sap.com/docs/sap-cloud-appliance-library/documentation/documentation) in SAP Cloud Appliance Library for an easy start without the need for system setup, as the `ZLOCAL` structure package is automatically available, as well as the needed ATC check variant and the material used for the gadget shopping cart entries.
>
### Test yourself

---
