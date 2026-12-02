# Pseudocode

Part of the [School Equipment Loans worked design](equipment-loan-design.md).

Read the numbered steps in order. **IN** identifies data a step needs, **OUT** identifies data it produces, and **IN/OUT** identifies data the step receives and can change. The refinement uses the same number as the step it breaks down.

![Design pseudocode with numbered steps, data flow beside each step, and a refinement of step 3.2. A text version follows.](loan-pseudocode.svg)
{: style="text-align: center;" }

## Top-level design and data flow

| Step | Top-level design | Data flow |
| --- | --- | --- |
| 1 | Get the equipment ID and requested loan length | OUT: raw ID, raw loan length |
| 2 | Validate the request | IN: raw ID, raw loan length<br>OUT: validation result, equipment ID, days |
| 3 | IF the request is valid |  |
| 3.1 | &nbsp;&nbsp;&nbsp;&nbsp;Find the equipment in the catalogue | IN: catalogue, equipment ID<br>OUT: matching item or NULL |
| 3.2 | &nbsp;&nbsp;&nbsp;&nbsp;Decide whether to record the loan | IN: matching item or NULL, days<br>OUT: result message<br>IN/OUT: matching item if the loan is approved |
|  | ELSE |  |
| 3.3 | &nbsp;&nbsp;&nbsp;&nbsp;Set the result to the validation message | IN: validation result<br>OUT: result message |
|  | END IF |  |
| 4 | Display the result message to staff | IN: result message |


The catalogue is already available and contains unique equipment IDs. Step 2 trims the ID, checks that it is present, converts it to uppercase, and checks that the loan length is a positive whole number. If validation fails, it supplies a message for step 3.3.

## Refinement of step 3.2

```text
3.2.1    IF no matching item was found
             Set the result to “Equipment ID not found”
3.2.2    ELSE IF the item is already on loan
             Set the result to “This item is already on loan”
3.2.3    ELSE
3.2.3.1      Get the maximum loan length for this item
3.2.3.2      IF the requested days exceed that limit
                 Set the result to a message stating the limit
             ELSE
3.2.3.3          Mark the item as on loan
                 Set the result to a confirmation with the equipment ID
             END IF
         END IF
```

For an available specialist camera, the maximum is 2 days. A request for 3 days reaches step 3.2.3.2 and produces the limit message. A request for 2 days reaches step 3.2.3.3 and marks the camera as on loan.

[Advanced Higher course specification, Design](https://www.sqa.org.uk/files_ccc/ah-course-spec-computing-science.pdf#page=11)
