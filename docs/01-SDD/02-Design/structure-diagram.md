# Structure diagram

Part of the [School Equipment Loans worked design](equipment-loan-design.md).

![Process loan request calls Read inputs, Validate inputs, Find equipment, Apply loan rules, and Display result.](loan-structure.svg)
{: style="text-align: center;" }

Start with **Process loan request** at the top. Each branch connects it to a subprogram it calls. The branches show how the program is broken down. Use the pseudocode to determine when each call runs and which values it passes. For example, **Find equipment** runs only when the inputs pass validation.
