---
parser: v2
description: In this tutorial, you will enable the ADT MCP Server that is built into ABAP Development Tools for VS Code and verify that the ADT MCP Tools are available.
auto_validation: true
primary_tag: programming-tool>abap-development
tags: [  tutorial>beginner, programming-tool>abap-development, software-product>sap-business-technology-platform, software-product>sap-ai-core, topic>artificial-intelligence]
time: 15
author_name: Wolfgang Woehrle
author_profile: https://github.com/wwoehrle2024
---

# Enable the ADT MCP Server in ABAP Development Tools for VS Code

## You will learn:

- How to enable the **ADT MCP Server**, which is built into **ABAP Development Tools for VS Code**
- How to verify that the ADT MCP Tools are available

In this tutorial, you will enable the **ADT MCP Server**, that is built into **ABAP Development Tools for VS Code**, and verify that the ADT MCP Tools are available.

## Basics
The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) is an open-source standard that allows AI models to securely communicate with external tools, applications, and data sources through a common protocol.

The **ABAP Development Tools for Visual Studio Code** (ADT) extension contains the **ADT MCP server** as a local HTTP server that runs inside the ADT extension. It implements the Model Context Protocol (MCP) to call ADT MCP tools in a structured, authenticated way and exposes ABAP development capabilities as ADT MCP Tools. 

This means that  the ADT MCP server exposes a set of ABAP development tools (so-called ADT MCP Tools) to any MCP-compatible AI assistant. This allows you to create packages, to create transport requests, to generate complete RAP applications, activate objects, and more through natural language prompts. 

## Quick Overview 

First you need to [enable the ADT MCP server](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/enabling-adt-mcp-server) in the settings of your ABAP Development Tools (ADT) extension manually. Otherwise, the coding agent has no access to the ADT MCP Tools.  

You will use your coding agent in **Agent** mode together with the ADT MCP Tools to generate a RAP UI service using the ABAP Cloud Generator and to create a complete transactional app ('Travel' + 'Booking' entities)—all driven by prompts in human natural language using the coding agent that is connected through the **Chat** view. 

>ℹ️ **Note**:  
>- This hands-on session uses [**GitHub Copilot**](https://docs.github.com/en/copilot/get-started/quickstart) as a coding agent. You can also use other Chat-based coding agent as well as Command Line Interface (CLI)-based coding agents, such as [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code).  
>- When you use the ADT MCP Server, consider the [ADT Security Considerations and Recommendations](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/security-recommendations-and-considerations).

## Further Information
- [ADT MCP Tools](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/mcp-tools?locale=en-US) 
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [Agentic AI for ABAP Development](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/agentic-ai-development?locale=en-US)  


## Prerequisites

You have installed a supported coding agent extension and have purchased a license for it

You have installed Visual Studio Code and the [**ABAP Development Tools for Visual Studio Code**](https://developers.sap.com/tutorials/abap-environment-adt-vscode/) extension into your VS Code installation.
 
ℹ️ **Information**: This hands-on session is based on [GitHub Copilot](https://github.com/features/copilot). 

## Procedure

### Enable the ADT MCP Server
[^Top of page](#)

> Enable the built-in ADT MCP Server in the settings of the ADT for VS Code extension.

<details>
  <summary>🔵 Click to expand</summary>

1. Open the **Command Palette** with **`Ctrl+Shift+P`** (macOS: **`Cmd+Shift+P`**).

2. Type **Preferences: Open Settings (UI)** and select the finding from the list.

   The **Settings** landing page is opened. Click into the search bar.
   
   ![Search bar on the Settings page.](ex01_settings_vs_code_initial.png)

2. In the search bar, type:

   ```
   adt mcp
   ```
   The findings in the **Extensions > ABAP Development** node are displayed.


3.  Locate the **Adt: Enable MCP Server** setting (or similar) and select the checkbox.

      ![ADT MCP server setting enabled](ex01_adt_settings_enable_mcp.png)

4. [Optional:] If relevant, you can configure the **MCP server port** manually.   
   > ℹ️ **Note**: The default is '2236'. Only change this if port '2236' is occupied on your machine. Proceed then as follows:  
   a. Search for **ADT MCP port** in the settings.   
   b. Set it to the relevant port between '0' and '65535'.

   ![ADT MCP server port](ex01_adt_mcp_server_port.png)
   

5. To make the enablement effective, choose **Reload Visual Studio Code** if prompted, or close and reopen Visual Studio Code.

   > ⚠️ **Important**: 
   >- Make sure your destination is still added to the workspace and you are logged on to the ABAP system. The ADT MCP server only starts once a destination is active in the workspace.
   >- When starting the ADT MCP server, a token is initially generated and will be used to access the ADT MCP server. When enabling the checkbox from above the first time, it may take a few seconds until the token will be generated and displayed.  
   >  
   > ![Sample for a generated token](ex01_adt_mcp_token.png)  
   
</details>

---

### Enable the ADT Edit File Tool to Modify ABAP Development Objects When Using CLI-Based Coding Agents
[^Top of page](#)

> (Optional:) You can allow native edit tools of the coding agent to edit ABAP development objects.  


> ℹ️ **Important Note**:  
>- This setting is only relevant when you use a CLI-based coding agent, e. g. Claude Code. So, this setting is **not** relevant when you use the Chat-based coding agents, such as GitHub Copilot.  
>- Only when selecting this checkbox, ADT for VS Code uses the virtual file system implementation that can be accessed by the native edit tools of the coding agent. In this case, also the correct transport handling is ensured.  

<details>
  <summary>🔵 Click to expand</summary>
  
1. Reopen the ADT MCP settings. See [Enable the ADT MCP Server](#exercise-11-enable-the-adt-mcp-server)

2.  Locate the **Adt > Mcp Server: Enable Edit File Tool For ABAP Objects** setting (or similar) and select the checkbox.

      ![Checkbox to enable the native VS Code edit tools to edit ABAP development tools](ex01_adt_mcp_tools_edit_area.png)

 The checkbox is marked as selected. Now, CLI-based coding agents can edit ABAP development objects. 
 
 ![Checkbox to enable the allowlist](ex01_adt_mcp_tools_edit_active.png)

</details>

---

### Add the Destination and ABAP Package to the Allowlist
[^Top of page](#)

> Allow the ADT MCP Tools to access the development objects in your ABAP package through your destination.
   
   > ℹ️ **Note**: To enable ADT MCP Tools access to destinations, packages, and namespaces, you need to add them to the respective allowlist. Otherwise, the ADT MCP Tools have no access to the development objects.

<details>
  <summary>🔵 Click to expand</summary>

1. Reopen the ADT MCP settings. See [Enable the ADT MCP Server](#exercise-11-enable-the-adt-mcp-server)

2.  Locate the **Adt > Mcp Server: Access Restrictions Enabled** setting (or similar) and select the checkbox.

   ![Checkbox to enable the allowlist](ex01_adt_mcp_allowlist1.png)

3.  In the section **Adt > Mcp Server: Access Restrictions**, check the **Edit** icon for the **Item** 'destinations' and enter the name of your destination 'RAP130' as **Value**. 

   ![ADT MCP Server setting enabled](ex01_adt_mcp_allowlist2a.png)


4. Enter the name of your ABAP package 'ZRAP130_###' for the **Item** 'packages-objectChanges' as **Value** on the same way.

   ![ADT MCP Server setting enabled](ex01_adt_mcp_allowlist3.png)

5. Confirm with **OK**.

The destination and the ABAP package are added to the allowlist and can now be accessed through the ADT MCP server.

![Display of the allowed destinations](ex01_adt_mcp_allowlist4.png)

</details>

---

### Verify the ADT MCP Server is Running
[^Top of page](#)

> Check and verify that the ADT MCP server has been started and is running.

> ℹ️ **Note**: To use the ADT MCP Tools in ADT for VS Code, the ADT MCP Server needs to run. 

<details>
  <summary>🔵 Click to expand</summary>

You have the following methods for verification:

**Method 1: Check for the startup notification**

1. Look at the bottom-right corner for a notification in the status bar.

2. Select the **Notifications** icon with the bell from the status bar on the right bottom.

   ![ADT MCP Server running](ex01_mcp_running.png)

**Method 2: Check using the MCP server list**

1. Open the **Command Palette** (**`Ctrl+Shift+P`**).

2. Type ...  

   ```
   >MCP:List Servers
   ```

3. Select **`MCP: List Servers`** from the list.  

    You should see an entry for **ADT MCP Server** in the quick pick list.
   
   ![MCP Server listed and running](ex01_mcp_list_servers.png)

4. If the **ADT MCP Server** is stopped, select the entry and choose **Start Server**.

   ![MCP Server listed and running](ex01_mcp_list_server_started.png)

   After selection, the ADT MCP server is displayed as running.

   ![Running ADT MCP server](ex01_mcp_server_running.png)



**Method 3: Check the display in the Output view**

1. Open the **Output** view beneath the editor.

   ![MCP Server listed in the Output view](ex01_output_server.png)

2. Select **MCP: ADT MCP Servers** from the drop-down list in the integrated toolbar.

   Then, the status will be displayed in the **Output** view.

   ![MCP Server listed and running in the Output view](ex01_output_verfication_mcp.png)

**Troubleshooting**

If the ADT MCP server does not appear or fails to start:

1. Disable and re-enable the **Adt: Enable MCP Server** setting.

2. Remove the destination folder from the workspace by choosing **Remove Folder from Workspace** from the context menu. 

3. Add it back from the command palette (**`Ctrl+Shift+P`** (macOS: **`Cmd+Shift+P`**)) and choose **Add Destination as Folder to Workspace**.

4. Type ...
   ```
   ABAP: Add Destination as Folder to the Workspace...
   ```

4.  Select **`>ABAP: Add Destination as Folder to the Workspace...`** from the list. 

5. Enter/select the name of the destination and confirm.

6. Restart Visual Studio Code.

</details>

---

### Verify the Availability of the ADT MCP Tools in the Chat View
[^Top of page](#)

> Open the **Chat** view of your coding agent in the agent mode. Confirm that the ADT MCP Tools are available.

<details>
  <summary>🔵 Click to expand</summary>

1. If the **Chat** view is not displayed by default, open the GitHub Copilot **Chat** view in Visual Studio Code.  

   You have the following possibilities to do this:  
    >- Click the **Copilot** icon in the **Activity Bar** (left), **or**
    >- choose *`View`* > *`Chat`* from the menu, **or**
    >- press **`Ctrl+Shift+I`** (macOS: **`Cmd+Shift+I`**)  

2. Click the **Configure Tools** (tools wrench icon) button in the Copilot chat input bar.  
   A quick pick list appears showing available tool providers. 

      ![Icon to open the Configure Tools dialog](ex01_configure_tools_icon.png)

      Here, you see the **ADT MCP Server** node with a list of the available ADT MCP Tools, e.g., 'abap_generators-list_generators', 'abap_creation-create_object', and so on.

      ![List of the available ADT MCP Tools](ex01_adt_mcp_server_tools_list.png)

3. Check and ensure that the ADT MCP Tools are **checked/enabled** in the list.
   
   > ℹ️ **Information**: 
   If you see the ADT MCP server and its ADT MCP Tools are listed, your setup is complete!

</details>

---

### Handle a Temporary Issue of VS Code When Using the ADT MCP Server
[^Top of page](#)

> (Mandatory:) Currently, there is an [issue](https://community.sap.com/t5/abap-forum/i-can-t-see-any-adt-specific-mcp-tools-in-the-tools-currently-available-to/td-p/14521596) when using GitHub Copilot in **ADT for Visual Studio Code**. To use your coding agent in this hands-on session, you need to set the relevant property. Otherwise, an error is displayed when you start ADT MCP Server. As a consequence, you cannot use then the ADT MCP Tools.

<details>
  <summary>🔵 Click to expand</summary>

1. Open the **Chat** view (**`Ctrl+Shift+I`** (macOS: **`Cmd+Shift+I`**)).

2. [Optional:] If you have already opened the **Chat** view and have already ran a prompt, you need to open a new chat. To do this, choose the **+** drop-down menu from the integrated toolbar on top and choose **New Chat (Ctrl+N)**

      ![Open a new chat](ex01_error_new_chat.png)

3. Choose **Copilot** from the toolbar on the bottom of the **Chat** view.

      ![Change the Copilot property](ex01_error_toolbar1.png)

4. Choose **Local** from the menu to be opened.
      ![Select the Local property](ex01_error_toolbar2.png)
   
You have now selected the relevant property that enables your coding agent to use the ADT MCP Server. 
![Display of the Local property](ex01_error_result.png)

</details>

---

### Summary & Next Exercise
[^Top of page](#)

In this exercise, you have successfully ...
- enabeled the settings and checked the availability of the ADT MCP Server and the ADT MCP Tools.

   > ℹ️ **Hint**: To test and learn working with Agentic AI ABAP development in ADT for VS Code, you can run the [RAP130 - Build SAP Fiori Apps with ABAP Cloud and SAP Joule for Developers in Visual Studio Code](https://github.com/SAP-samples/abap-platform-rap130) tutorial.