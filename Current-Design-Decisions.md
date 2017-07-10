Some thoughts on design decisions...

### Lookups
There are some general lookup methods in the KAMP core, located at: edu.kit.ipd.sdq.kamp.architecture.ArchitectureModelLookup. These lookups cannot be generated. They are used by custom lookups inside several KAMP modules.

E.g. the BPArchitectureModelLookup uses some of these core lookups. Our mission is to generate lookup methods like those located inside the specific KAMP modules. We might use the core Lookup methods to accomplish that.