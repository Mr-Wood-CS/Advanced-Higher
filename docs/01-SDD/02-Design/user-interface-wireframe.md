# User-interface wireframe

Part of the [School Equipment Loans worked design](equipment-loan-design.md).

![The loan form shows fields for equipment ID and loan length, a Record loan button, a validation message area and a result panel.](loan-wireframe.svg)
{: style="text-align: center;" }

| Wireframe label | What happens |
| --- | --- |
| Equipment ID | Staff enter the identifier of the item to lend. |
| Loan length | Staff enter the number of days as a positive whole number. |
| Validation message | The form asks staff to correct a missing ID or invalid loan length before looking up the item. |
| Record loan | Runs the input check, searches the catalogue and applies the loan rules. A successful request updates the item's status. |
| Result | Displays a confirmation or explains why the loan could not be recorded. |
