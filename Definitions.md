A few definitions that will help you understand the code:

## Block
A block is a group of conditions (rules) on the degree audit. This is the primary unit of organization. Blocks have overall completion statuses that work similarly to rules (overall block status is not yet implemented in the parser).

Blocks have:
- A block ID (such as `Block-RA001729`)
- A block label (such as `OTHER-GENEDCSATUCA`)
- A block title, with spaces HTML-encoded (such as `BlockTitle-B.S.%20Major%20Requirements`)
- A list of one or more rules

## Rule
Rules are conditions that must be met, and can have several states (defined below). A block is made up of one or more rules.

Rules always have a title, and may contain optional rule data, such as text, possible classes, or links to other blocks. They are most commonly satisfied by completion of classes listed in the rule data, but other conditions may be specified via text instead.

### Incomplete (`RuleStatus.INCOMPLETE`)
Appears visually with a red background and an empty red box.
Can either contain:
- No data
- A link to another block. This is most commonly seen in the very first "summary" block, visually presented as "See XXXXXXX section". The href of the link is a block ID (`Block-RA000000`).
- One or more courses that satisfy the rule. (More detail about this in [Parsing Courses](#).)
- A text description of how the rule is satisifed

Incomplete rules can be considered "needed" (primarily referenced in `RuleAdviceTitleNeeded`). All other rule statuses are considered "not needed".

### In Progress/Partially Complete (`RuleStatus.PARTIAL`)
Appears visually with a blue background and a blue box containing a tilde (~).
Can either contain:
- No data
- One or more applied classes, along with grade and some other information.

### Complete (`RuleStatus.COMPLETE`)
Appears visually with a green background and a green box containing a check.
Can either contain:
- No data
- One or more applied classes, along with grade and some other information.