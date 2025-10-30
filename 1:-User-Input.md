This submethod specifies what sort of clean-up will be performed. Operators pick from a list of approved workflows, select the appropriate labware, and (optionally) where in the workflow the instrument will start from
 
## Workflow Selection
To avoid all of the information being stored in the Hamilton method (specifically the .med & .hsl files), a significant amount of the information is stored in JSON files. These can be found here: `[REPO]/.config/`. The benefits of this approach are two-fold: variables can be easily accessed without launching the method editor, & version control of variables is significantly easier. Each run requires three JSONS:
1. A list of the approved workflows `_ApprovedWorkflows.json`
2. Labware definitions for consumables `_LabwareConfig.json`
3. Workflow-specific variables `SGE - IL2_PCR_XP.json`

To ensure these config files can be located regardless of where the repo is cloned, their file path is generated at run-time, relative to the location of the `Generic_Bead_CleanUp.hsl` method file.

While we could get all of the JSON files in the .config folder, this wouldn't account for any workflows in development, testing or validation. A dedicated list ensures only the validated methods are available

Once all of the approved workflows have been acquired, we present them to the operator for their selection.

Within each workflow .json is a list of the relevant steps to be performed. We compare this to a master list of _every_ step possible. If this workflow is performing the step, we add it to an array `o_arrCurrentWorkflowSteps`. By doing this, we can have additional steps in the method, which don't necessarily have to be run. We can also modify the array later on to start the method 