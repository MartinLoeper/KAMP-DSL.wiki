### Why does this project exist?
We want to create a Domain-Specific Language in order to simplify some common source code patterns which are used throughout KAMP module creation.

This relates primarily to:
- lookup methods
- modification mark insertion methods

### How do I build the rules?
There is a menu entry added to every KAMP project which states "Create Rule Definition File".
KAMP projects are identified by the modified folder inside the project root.

By clicking the menu entry, an action is triggered which creates a rules.karl file inside the project root.
This .karl file is associated with a custom xText editor. The user has to input valid language constructs of our DSL. The xText plugin validates the user's code and integrates it into the KAMP framework at runtime each time a build is triggered.

### When is the build triggered?
At the moment, a build is triggered each time the user makes a change (and thus changes the "dirty" flag of the rules.karl file) and saves it.

### Multiple .karl files
A user could create multiple .karl files, but this is discouraged.
It is recommended that the user uses the context menu entry and creates the rules.karl file.

Multiple .karl files will be merged into one single model at runtime.

### How is KAMP-DSL integrated into KAMP?
The xText editor creates a custom Eclipse plugin project (PDE Project) next to your KAMP project at runtime. We call this the "rules" plugin.

The additional project has the *-rules* suffix assigned.
That means that if your KAMP file is named *MyProject*, the xText plugin is named *MyProject-rules*.

The rules plugin creates an equinox bundle which is injected into Eclipse's Equinox runtime each time a change to the .karl file is persisted. You can trigger a new registration by clicking the context menu item *Compile and Inject Rules*.

A manual registration is necessary in particular if you made changes to the rule plugin's source code instead of the .karl file as described below.

### What can I do with this plugin?
You can generate code by [[writing our DSL's karl grammar into the .karl file|karl-grammar-usage]].
Furthermore you can extend the generated source code by navigating into the rules project.

You must not edit any files of the rules project which are outside the src package as they might be regenerated. That effectively overwrites your changes to them.

You are allowed to [[write custom rules and extend existing ones|source-code-usage]] inside the src folder.
Please use the *RuleProviderImpl.class* as the entry point for custom rule registration.