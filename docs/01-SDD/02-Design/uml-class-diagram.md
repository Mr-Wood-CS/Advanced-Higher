# UML class diagram

Part of the [School Equipment Loans worked design](equipment-loan-design.md).

![LoanDesk stores an array of Equipment objects. Equipment declares private typed ID and loan-status fields and public methods. StandardEquipment and SpecialistEquipment inherit from Equipment and override maxLoanDays.](loan-classes.svg)
{: style="text-align: center;" }

A `+` means public and a `−` means private. Constructors have the same name as their class and initialise the ID and loan status. An open triangle points from a subclass to its superclass. Both subclasses override `maxLoanDays()`, so the same call returns 7 for standard equipment and 2 for specialist equipment. In `LoanDesk`, `Equipment[]` denotes the catalogue array. It can contain objects of either subclass.
