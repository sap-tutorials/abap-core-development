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

The **ABAP Development Tools for Visual Studio Code** (ADT) extension provides the **ADT MCP Server** as a local HTTP server that runs inside the ADT extension. It implements the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) to call [ADT MCP Tools](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/mcp-tools?locale=en-US) in a structured, authenticated way and exposes a set of ABAP development capabilities (e. g. to create packages, to create transport requests, to generate complete RAP applications, activate objects, and more) as [ADT MCP Tools](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/agentic-ai-development?ai=true) to any compatible coding assistant. 

This tutorial focuses on the capabilities that are launched through the **Chat** view where ABAP developers enter a prompt with the relevant tasks in natural language. The ADT MCP Server handles then the use of the relevant ADT MCP Tools.

To benefit from **ABAP development with Agentic AI**, you need to enable the ADT MCP Server.

In this tutorial, you will learn ...

- how to enable the **ADT MCP Server**, that is build-in **ABAP Development Tools for VS Code**, and verify that the ADT MCP Tools are available.  

- how to verify that the ADT MCP Tools are available.

## Prerequisites

You have installed ...  

1. [**Visual Studio Code**](https://code.visualstudio.com/).

2. the [**ABAP Development Tools for Visual Studio Code**](https://marketplace.visualstudio.com/items?itemName=SAPSE.adt-vscode) extension into your Visual Studio Code installation.

3. the Visual Studio Code extension of the supported coding agent into your Visual Studio Code installation and you have purchased a valid license.
 
## Further Information

- For further installation information, see the [ABAP Development Tools for Visual Studio Code](https://developers.sap.com/tutorials/abap-environment-adt-vscode/) tutorial.  
- When you use the ADT MCP Server, consider the [ADT Security Considerations and Recommendations](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/security-recommendations-and-considerations).
- This tutorial uses [**GitHub Copilot**](https://docs.github.com/en/copilot/get-started/quickstart) as a coding agent. You can also use other Chat-based coding agents. In addition, you can also use a coding agent that works with a  command line interface (CLI), such as [Claude Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code).  
- To test and learn working with ABAP development with Agentic AI using ADT for VS Code, you can run the [RAP130 - Build SAP Fiori Apps with ABAP Cloud and SAP Joule for Developers in Visual Studio Code](https://github.com/SAP-samples/abap-platform-rap130) tutorial. 

## Exercises

### Enable the ADT MCP Server
[^Top of page](#)

> Enable the built-in ADT MCP Server in the settings of the ADT for VS Code extension.

<details>
  <summary>🔵 Click to expand</summary>

1. Open the **Command Palette** with **`Ctrl+Shift+P`** (macOS: **`Cmd+Shift+P`**).

2. Type **Preferences: Open Settings (UI)** and select the finding from the list.

   The **Settings** landing page is opened.
   
   ![Search bar on the Settings page.](ex01_settings_vs_code_initial.png)

2. In the search bar, type:

   ```
   adt mcp
   ```
   The findings in the **Extensions > ABAP Development** node are displayed.


3.  Locate the **Adt: Mcp Server: Enabled** setting (or similar) and select the **Enable ADT MCP Server.** checkbox.

      ![ADT MCP server setting enabled](ex01_adt_settings_enable_mcp.png)

4. [Optional:] If relevant, you can configure the **ADT server port** manually.   

   > ℹ️ **Note**: The default port is '2236'. If the port '2236' is occupied on your machine, you need to change it. Proceed then as follows:  
   a. Search for **Adt > Mcp Server: Port** in the settings.   
   b. Set it to the relevant port between '0' and '65535'.

   ![ADT MCP server port](ex01_adt_mcp_server_port.png)
   

5. To make the enablement effective, choose **Reload Visual Studio Code** if prompted, or close and reopen Visual Studio Code.

   > ⚠️ **Important**: 
   >- Make sure your destination is still added to the workspace and you are logged on to the ABAP system. The ADT MCP Server only starts once a destination is active in the workspace.  
   >- When starting the ADT MCP Server, a token is initially generated and will be used to access the ADT MCP Server. You can find it in the settings under **Adt > Mcp Server: Token**.   
   > ℹ️ **Note**: When enabling the ADT MCP Server the first time, it may take a few seconds until the token will be generated and displayed.    
   > ![Sample for a generated token](ex01_adt_mcp_token.png)  
   
</details>

---

### Enable the MCP Edit File Tool to Modify ABAP Development Objects (Optional)
[^Top of page](#)

>(Optional:) You can allow native MCP edit tools of your coding agent to edit ABAP development objects.  
>
> ℹ️ **Note**:  
>The native MCP edit file tool is disabled by default to prevent unintentional changes to ABAP objects through the ADT MCP Server.  
>If you select the **Adt > Mcp Server: Enable Edit File Tool For ABAP Objects** checkbox in the settings, the ABAP Development Tools extension uses the virtual file system implementation that can be accessed by the MCP native edit tools of your coding agent. In this case, the correct transport handling is also ensured. For more information, see [Enabling ADT MCP Server](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/enabling-adt-mcp-server) 

<details>
  <summary>🔵 Click to expand</summary>
  
1. Reopen the ADT MCP settings. See [Enable the ADT MCP Server](#exercise-11-enable-the-adt-mcp-server)

2.  Locate the **Adt > Mcp Server: Enable Edit File Tool For ABAP Objects** setting (or similar) and select the **Enable the Edit file tool for editing ABAP objects using the ADT MCP Server.** checkbox.

      ![Checkbox to enable the native VS Code edit tools to edit ABAP development tools](ex01_adt_mcp_tools_edit_area.png)

 The checkbox is marked as selected. Now, the relevant coding agents are able to edit ABAP development objects as expected. 
 
 ![Checkbox to enable the allowlist](ex01_adt_mcp_tools_edit_active.png)

</details>

---

### Add the Destination and ABAP Package to the Allowlist
[^Top of page](#)

> Allow the ADT MCP Tools to access development objects in your your destination and specific ABAP packages.
   
   > ℹ️ **Note**: To enable ADT MCP Tools access to destinations and ABAP packages, you need to add them to the respective allowlist. Otherwise, the ADT MCP Tools are not able to create, update, or delete the development objects.

<details>
  <summary>🔵 Click to expand</summary>

1. Reopen the ADT MCP settings. See [Enable the ADT MCP Server](#exercise-11-enable-the-adt-mcp-server)

2.  Locate the **Adt > Mcp Server: Access Restrictions Enabled** setting (or similar) and select the checkbox.

   ![Checkbox to enable the allowlist](ex01_adt_mcp_allowlist1.png)

3.  In the section **Adt > Mcp Server: Access Restrictions**, check the **Edit** icon for the **Item** 'destinations' and enter the name of your destination as **Value**. 

   ![ADT MCP Server setting enabled](ex01_adt_mcp_allowlist2a.png)


4. Enter the name of your ABAP package for the **Item** 'packages-objectChanges' as **Value** on the same way.

   ![ADT MCP Server setting enabled](ex01_adt_mcp_allowlist3.png)

5. Confirm with **OK**.

The destination and the ABAP package are added to the allowlist and can now be accessed through the ADT MCP server.

![Display of the allowed destinations](ex01_adt_mcp_allowlist4.png)

</details>

---

### Verify the ADT MCP Server is Running
[^Top of page](#)

> Check and verify that the ADT MCP Server has been started and is running.

> ℹ️ **Note**: The ADT MCP Tools can only be used when ADT MCP Server is running. 

<details>
  <summary>🔵 Click to expand</summary>

1. To check the startup notification, look at the bottom-right corner for a notification in the status bar.

2. Select the **Notifications** icon with the bell from the status bar on the right bottom.

   ![ADT MCP Server running](ex01_mcp_running.png)

   
</details>

---

### Start the MCP Server
[^Top of page](#)

> If the ADT MCP Tools are not available, check the availability of the ADT MCP Server and start the ADT MCP Server.

<details>
  <summary>🔵 Click to expand</summary>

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



**Alternative: Check the display in the Output view**

1. Open the **Output** view beneath the editor.

   ![MCP Server listed in the Output view](ex01_output_server.png)

2. Select **MCP: ADT MCP Servers** from the drop-down list in the integrated toolbar.

   Then, the status will be displayed in the **Output** view.

   ![MCP Server listed and running in the Output view](ex01_output_verfication_mcp.png)

**Troubleshooting**

If the ADT MCP server does not appear or fails to start:

1. Disable and re-enable the **Adt: Mcp Server: Enabled** setting.

2. Remove the destination folder from the workspace by choosing **Remove Folder from Workspace** from the context menu. 

3. Add it back from the command palette (**`Ctrl+Shift+P`** (macOS: **`Cmd+Shift+P`**)) and choose **Add Destination as Folder to Workspace**.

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

1. If the **Chat** view is not displayed by default, open the **Chat** view in Visual Studio Code.  

   You have the following possibilities to do this:  
    >- Choose *`View`* > *`Chat`* from the menu, **or**
    >- press **`Ctrl+Shift+I`** (macOS: **`Cmd+Shift+I`**)  

2. Click the **Configure Tools** (tools wrench icon) button in the chat input bar.  

   A quick pick list appears showing available tool providers. 

      ![Icon to open the Configure Tools dialog](ex01_configure_tools_icon.png)

      Here, you see the **ADT MCP Server** node with a list of the available ADT MCP Tools, e.g., 'abap_generators-list_generators', 'abap_creation-create_object', and so on.

      ![List of the available ADT MCP Tools](ex01_adt_mcp_server_tools_list.png)

3. Check and ensure that the ADT MCP Tools are **checked** in the list.
   
   > ℹ️ **Information**: If you see the ADT MCP Server and its ADT MCP Tools are listed, your setup is complete!

</details>

---

### Handle a Temporary Issue of VS Code When Using the ADT MCP Server
[^Top of page](#)

(Mandatory:) Currently, there is a temporary [issue](https://community.sap.com/t5/abap-forum/i-can-t-see-any-adt-specific-mcp-tools-in-the-tools-currently-available-to/td-p/14521596) when using GitHub Copilot in **ADT for Visual Studio Code**.

> ℹ️ **Information**: To use your coding agent in this tutorial, you need to set the relevant property. Otherwise, an error is displayed when you start ADT MCP Server. As a consequence, you cannot use the ADT MCP Tools.

<details>
  <summary>🔵 Click to expand</summary>

1. Open the **Chat** view (**`Ctrl+Shift+I`** (macOS: **`Cmd+Shift+I`**)).

2. [Optional:] If you have already opened the **Chat** view and have already ran a prompt, you need to open a new chat. To do this, choose the **+** drop-down menu from the integrated toolbar on top and choose **New Chat (Ctrl+N)**

      ![Open a new chat](ex01_error_new_chat.png)

3. Choose **Copilot** from the toolbar on the bottom of the **Chat** view.

      ![Change the Copilot property](ex01_error_toolbar1.png)

4. Choose **Local** from the menu to be opened.
      ![Select the Local property](ex01_error_toolbar2.png)
   
Your coding agent can now access the ADT MCP Server and use the ADT MCP Tools. 
![Display of the Local property](ex01_error_result.png)

</details>

---

### Summary & Next Exercise
[^Top of page](#)

In this exercise, you have successfully ...
- enabeled the relevant settings and checked the availability of the ADT MCP Server and the ADT MCP Tools.
- learned how to handle a temporary issue.