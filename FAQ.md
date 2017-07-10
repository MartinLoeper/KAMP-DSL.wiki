# Why does this project exist?
We want to create a Domain-Specific Language in order to simplify some common source code patterns which are used throughout KAMP module creation.

This relates primarily to:
- Lookup methods

# How do I build the rules?
There is a menu entry added to every KAMP project which states "Create Rule Definition File".
KAMP projects are identified by the modified folder inside the project root.

By clicking the menu entry, an action is triggered which creates a rules.karl file inside the project root.
This .karl file is associated with a custom xText editor. The user has to input valid language constructs of our DSL. The xText plugin validates the user's code and integrates it into the KAMP framework at runtime each time a build is triggered.

# When is the build triggered?
At the moment, a build is triggered each time the user makes a change (and thus changes the "dirty" flag of the rules.karl file) and saves it.

# Multiple .karl files
A user could create multiple .karl files, but this is discouraged.
It is recommended that the user uses the context menu entry and creates the rules.karl file.

Multiple .karl files will be merged into one single model at runtime.

# How does the KAMP-DSL module integrate into KAMP?
The xText editor creates a custom Eclipse plugin project (PDE Project) next to your KAMP project at runtime.

The additional project has the *-rules* suffix assigned.

That means that if your KAMP file is named *MyProject*, the xText plugin is named *MyProject-rules*.

# What can I do with this plugin?
