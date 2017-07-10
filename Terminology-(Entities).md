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