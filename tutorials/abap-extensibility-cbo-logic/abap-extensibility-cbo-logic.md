---
parser: v2
auto_validation: true
primary_tag: programming-tool>abap-development
tags: [ tutorial>beginner, tutorial>license, programming-tool>abap-extensibility, topic>cloud, software-product>sap-s-4hana-cloud ]
time: 20
author_name: Peter Persiel
author_profile: https://github.com/peterpersiel
---
<!--DONE with BGO/100 -->
# Implement Logic for a Custom Business Object

<!-- description -->Control your custom business object application with ABAP logic 

## You will learn  

- How to enable logic implementation for a custom business object
- How to implement changing custom business object database
- How to implement checking a custom business object before saving
- How to implement saving or reject saving of a custom business object
- How to implement informing the end user about saving
- How to ease development and test already during implementation

## Prerequisites  

- **Authorizations:** Your user needs a business role with business catalog `Extensibility – Custom Business Objects` (ID: `SAP_CORE_BC_EXT_CBO`) and `Extensibility – Custom Logic` (ID: `SAP_CORE_BC_EXT_BLE`) in your **SAP S/4HANA Cloud Public Edition** system.

## Our example

An example spanning several tutorials will show extensibility along custom Bonus Management applications.

In the first parts, a manager wants to define a business object Bonus Plan for employees. A Bonus Plan is used to save employee specific rules for bonus entitlement.

>Tutorial last checked for feasibility with SAP S/4HANA Cloud Public Edition Release 2608.

---

### Make the key field read-only

As there was no back end implementation to set the mandatory key field `ID` so far, we were forced to set it from the UI to be able to save instances. Now, as we will implement the logic to set the ID in back end and nowhere else, we will set that key field to read-only for the UI.

1. Enter your SAP S/4HANA Cloud Public Edition system's SAP Fiori launchpad.

2. Start typing `Custom Business Objects` in the SAP Fiori launchpad search and open the app from the results.

    ![Custom Business Objects application from search results](FLP_search_resultCBO.png)

3. Select the business object `Bonus Plan` in **Custom Business Objects** application.

4. Start edit mode by choosing **Edit Draft**.

5. Switch to the **Fields** section.

6. Activate **Read-Only** for the key field `ID`.

    ![Check Read-Only box](CBO_checkReadOnly.png)

### Enable logic development

1. Switch to the **General Information** section.

2. Activate **Determination and Validation**.  

    ![Check Determination and Validation box](CBO_checkDeterminationAndValidation.png)

3. **Publish** the business object.

You can now implement two types of logic:

- **Determination** – Runs after each modification to a Bonus Plan instance from the UI. Only determination logic can modify custom business object data.
- **Validation** – Runs before each save of an instance. Validation logic checks the business object and determines whether the save can proceed. It provides end users with feedback, such as a confirmation of a successful save or the reason a save was rejected.

### Implement after modification logic

For published custom business objects without a draft version, you can implement logic.

1. Switch to the **Logic** section.

    ![Switch to Logic section](CBO_LogicSection.png)

2. Enter the after modification event logic which is a determination logic.

    ![Enter After Modification logic](CBO_go2AfterModify.png)

3. In the **Develop** section, choose **Edit** to change the published logic (which is still empty).

    ![Create Draft of logic implementation](CBO_logicEdit.png)

4. Determine and set static values:

    - Set the key field `ID` if it's still initial.

        >**Note:** The changing parameter `bonusplan` enables you to read current node data and change it.
        >
        >**Note:** You can access existing bonus plan data through the CDS view that corresponds to the business object's identifier (here: `YY1_BONUSPLAN`).
        >
        >**Note:** With the keyboard combination **CTRL + Space** you can access the code completion.
        >
        >![Code Completion](CBO_logicCodeCompletion.png)

        ```ABAP
        * set ID
        IF bonusplan-id IS INITIAL.
            SELECT MAX( id ) FROM yy1_bonusplan INTO @DATA(current_max_id).
            bonusplan-id = current_max_id + 1.
        ENDIF.
        ```

    - Set the unit of measure for the bonus percentages to `%` which is the unit for percentage,

        ```ABAP
        * set percentage unit
        bonusplan-lowbonuspercentage_u = bonusplan-highbonuspercentage_u = '%'.
        ```

    - Set the employee name from the employee ID,
        >**Note:** Extensibility offersthe helper class `CL_ABAP_CONTEXT_INFO` with the method `GET_USER_FORMATTED_NAME` that needs a user ID to return its formatted name

        ```ABAP
        * set Employee Name
        IF bonusplan-employeeid IS NOT INITIAL.
            bonusplan-employeename = cl_abap_context_info=>get_user_formatted_name( bonusplan-employeeid ).
        ENDIF.
        ```

5. Check the user input to determine the `IsConsistent` property.

    - Check that `ValidityStartDate` and `ValidityEndDate` are set and that `ValidityStartDate` is earlier in time than `ValidityEndDate`.

    - Check that factors and percentages are set correctly (all > 0, Percentages < 100, `LowBonusAssignmentFactor` < `HighBonusAssignmentFactor`)

    - Check that the employee ID is set

        ```ABAP
        * consistency check START
        IF bonusplan-validitystartdate IS INITIAL
        OR bonusplan-validityenddate IS INITIAL
        OR bonusplan-validitystartdate GE bonusplan-validityenddate
        OR bonusplan-lowbonusassignmentfactor IS INITIAL
        OR bonusplan-highbonusassignmentfactor IS INITIAL
        OR bonusplan-lowbonuspercentage_v IS INITIAL
        OR bonusplan-highbonuspercentage_v IS INITIAL
        OR bonusplan-lowbonuspercentage_v GE 100
        OR bonusplan-highbonuspercentage_v GE 100
        OR bonusplan-lowbonusassignmentfactor GE bonusplan-highbonusassignmentfactor
        OR bonusplan-employeeid IS INITIAL.
            bonusplan-isconsistent = abap_false.
        ELSE.
            bonusplan-isconsistent = abap_true.
        ENDIF.
        * consistency check END
        ```

6. **Save** the logic.

    ![Save logic without publishing](CBO_logicSave.png)

Alternatively, you can also change the logic in the **Compare** section which allows you to see for example the draft version and latest published version next to each other.

![View Draft and/or Published Version of logic](CBO_logicCompareVersions.png)

### Test during development and publish the logic

In the **Test** section, you can test the draft or latest published version of the logic with example runtime data. This data can also be saved as variant for later use.

1. Switch to the **Test** section.

2. Switch from the **Importing Parameters** to the **Changing Parameters** view. This will add the **Value Out** column.

3. Expand the `BONUSPLAN` node.

4. Enter the following data to the **Value In** column.

    | Field Name                  | Field Value  |
    |-----------------------------|--------------|
    | `validitystartdate`         | `2017-01-01` |
    | `validityenddate`           | `2017-12-31` |
    | `targetamount_v`            | `1000`       |
    | `targetamount_c`            | `EUR`        |
    | `lowbonusassignmentfactor`  | `1`          |
    | `highbonusassignmentfactor` | `3`          |
    | `lowbonuspercentage_v`      | `10`         |
    | `highbonuspercentage_v`     | `20`         |
    | `employeeid`                | `<any>`    |

    `employeeid` `<any>` shall be the one of a sales person that created sales orders with a net amount of more than 3000.00 EUR in 2017 and that are completed.

5. Execute the **Test** action.

6. A message appears telling that the test was executed.

7. You can see the node data after your logic was executed in the **Value Out** column.

    You can see that your logic works as `id`, `*percentage_u` fields, and `employeename` are filled as expected and `isconsistent` is `'X'`.

![Test logic](CBO_logicTest.png)

Go back to the **Develop** section and **Publish** the after modification Logic.

### Implement before save logic

1. Being in after modification logic, you can get to before save logic this way:

    - Go back to the application.

        ![Go Back in application](CBO_applicationBack.png)

    - On the **Logic** tab, go to the **Determination and Validation** section.

    - Enter the before save event logic which is a validation logic.

2. **Implement** the before save event with the following functionality.

    - If the bonus plan is consistent, it can be continued to save, if not, the save shall be rejected. In case of save, no further processing is needed and the logic can be left.
        >**Note:** The exporting parameter valid must be set to true for save and to false for save rejection.

        ```ABAP
        * decide about save rejection
        IF bonusplan-isconsistent EQ abap_true.
            valid = abap_true.
            RETURN.
        ELSE.
            valid = abap_false.
        ENDIF.
        ```

    - If the bonus plan is not consistent, write the first found error into the message and end the logic processing. These are the possible errors in detail:
        - `ValidityStartDate` and `ValidityEndDate` must be set
        - `ValidityStartDate` must be earlier in time than `ValidityEndDate`
        - Factors and Percentages must be > 0
        - Percentages must be < 100
        - `LowBonusAssignmentFactor` must be < `HighBonusAssignmentFactor`
        - Employee ID must be set

        ```ABAP
        * consistency error message START
        IF bonusplan-validitystartdate IS INITIAL OR bonusplan-validityenddate IS INITIAL.
            message = 'Validity Period must not be empty.'.
            RETURN.
        ELSEIF bonusplan-validitystartdate GE bonusplan-validityenddate.
            CONCATENATE 'Validity End Date' bonusplan-validityenddate 'must be later than Validity Start Date' bonusplan-validitystartdate '!' INTO message SEPARATED BY space.
            RETURN.
        ENDIF.

        IF bonusplan-targetamount_v IS INITIAL.
            message = 'Target Amount must be over 0!'.
            RETURN.
        ENDIF.

        IF bonusplan-targetamount_c IS INITIAL.
            message = 'Target Amount Currency must be set!'.
            RETURN.
        ENDIF.

        IF bonusplan-lowbonusassignmentfactor IS INITIAL
         OR bonusplan-highbonusassignmentfactor IS INITIAL.
            message = 'Assignment Factors must be over 0!'.
            RETURN.
        ENDIF.

        IF bonusplan-lowbonuspercentage_v IS INITIAL
         OR bonusplan-highbonuspercentage_v IS INITIAL.
            message = 'Percentages must be over 0!'.
            RETURN.
        ENDIF.

        IF bonusplan-lowbonuspercentage_v GE 100
         OR bonusplan-highbonuspercentage_v GE 100.
            message = 'Percentage must be below 100!'.
            RETURN.
        ENDIF.

        IF bonusplan-lowbonusassignmentfactor GE bonusplan-highbonusassignmentfactor.
            message = 'Low Bonus Factor must be smaller than High Bonus Factor!'.
            RETURN.
        ENDIF.

        IF bonusplan-employeeid IS INITIAL.
            message = 'Employee ID must be set!'.
            RETURN.
        ENDIF.
        * consistency error message  END
        ```

3. **Save**, **Test**, and **Publish** the before save logic

### Test via the UI

Once ensured that both logic implementations were successfully published, you can start testing the application like an end user via the UI.

1. Open the **Bonus Plans** application.
2. Open the bonus plan with the ID `1`.
3. **Edit** this bonus plan.
4. **Enter** the value `10` in the **Low Bonus Percentage** field.
5. **Save** the bonus plan. You can see that your business logic works as save fails due to the validation error message for missing percentage.
6. **Enter** the value `20` to the **High Bonus Percentage** field.
7. **Save** the bonus plan. Now, it will not be rejected and missing values will be filled by determination logic.

### Test yourself
