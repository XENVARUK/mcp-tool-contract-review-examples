# MCP tool review note

Copy this into a private pull request. Use a fictional input and short source references. Keep credentials, personal details and customer data out of the note.

| Review question | Your observation |
| --- | --- |
| Which tool and argument changed? | |
| What does the schema require? Cite the field or line. | |
| What does the guide or example say? Cite its location. | |
| Which single input exposes the difference? | |
| What can you prove from those sources? | |
| Which caller could be affected, and how? | |
| What have you checked? What remains untested? | |
| Which decision does the tool owner need to make? | |
| Which fields, examples or descriptions need updating? | |
| What should a later authorized test establish? | |

## Pull request comment

> The schema says **[rule]**. The guide says **[other rule]**. For **[example input]**, this means **[observable difference]**. Can you confirm **[decision]** and update **[specific files]**? We still need to verify **[open question]**.

Use a separate note for each conflict. After the edit, compare the same input with both sources again. Record any live test separately, with authorization.

[Back to the two synthetic examples](README.md)
