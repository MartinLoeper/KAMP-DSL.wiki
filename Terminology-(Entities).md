### Filter
A filter describes an instruction how to propagate marked elements by the user and compute the change analysis.

Filters are usually coded into the *\*ChangePropagationAnalysis* class of a KAMP module.
They use lookups in order to navigate from element to element.

### Lookup
A lookup describes the logic which is necessary to navigate between elements.

There are different types of lookups which are explained in the following subsections.

Lookups are defined i.a. in the *\*ArchitectureModelLookup* class of a KAMP module.

#### ForwardReference
TBD
#### BackwardReference
TBD

##### Self-Test
Explain: What is the difference between these two tules?
```
// we use the palladio component model (version 5.2)
import "http://palladiosimulator.org/PalladioComponentModel/5.2" as pcm

rule backward: pcm::OperationSignature <- pcm::EntryLevelSystemCall[operationSignature__EntryLevelSystemCall];
rule forward: pcm::EntryLevelSystemCall -> operationSignature__EntryLevelSystemCall;
```
At first glance they both return pcm::EntryLevelSystemCall elements. Can you spot the difference? ;)

This is basically a fundamental question concerning the understanding of Lookups. If one cannot answer it, he/she does not know how to choose between them appropriately.

###### Explanation
At first you should notice that rule 1 uses a forward reference and rule 2 uses a backward reference.
Then, you should determine the input which is consumed by these rules respectively. There, you will notice a difference: Rule 1 consumes elements of the type pcm::OperationSignature while rule 2 consumes elements of the type pcm::EntryLevelSystemCall.

By consuming we mean that it uses elements of this specific type as the entry point for the first lookup operation.

As you might have notices, both rules return the same type: pcm::EntryLevelSystemCall.
This is not so trivial for the first rule as you must remember that the return type of backward references is determined by the feature declared in square brackets.

So, let's finally spot the difference:

Rule 2 iterates over all marked EntryLevelSystem calls in our ResourceSet and returns their respective OperationSignatures. 
Rule 1 on the other side, iterates over all marked OperationSignatures and returns those which are references by any EntryLevelSystem call in our whole ResourceSet.

TBD: Create a schema in order to visualize