# Choosing data types and structures

Part of the [School Equipment Loans worked design](equipment-loan-design.md).

| What the program stores | Example | Type or structure | Why it fits |
| --- | --- | --- | --- |
| Equipment ID | `CAM-04` | String | IDs can contain letters, digits and punctuation. The ID is used for matching. |
| Requested loan length | `3` | Integer | The policy specifies whole days. The interface reads text first and converts it after validation. |
| Whether an item is on loan | `false` | Boolean | An item is either on loan or available. |
| One item and its behaviour | Specialist camera `CAM-04` | `SpecialistEquipment` object | The ID and loan status belong together. The object supplies its own loan limit. |
| The equipment catalogue | Standard tripod, specialist camera | One-dimensional array of `Equipment` objects | One sequence holds both types of equipment. The program can scan it to find a matching ID and then call that object's methods. |
