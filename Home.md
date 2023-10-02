# Control-Alt-Kaboom - Amazon Web Services

All AWS functionality that alt-kaboom utilizes is fully managed by Cloud-Formation. This is strictly enforced. Infrastructure As Code - a critical component of any devops strategy - allows for version-control, peer-review, testing and analysis, etc. By bringing it into the hands of developers with IDE's, GitHub and other tooling/services we effectively bring the infrastructure and services into the same wheel-house as our source code.


While using infrastructure as code is generally thought to simplify the management and maintenance of infrastructure resources, the tooling used in the alt-kaboom project initially feels a bit excessive and complex. It seems like Rube Goldberg was tasked with over-engineering the tool chain, but the reality is that each of the tools employed here augment and complement the others. They collectively enable the functionality that provides the same level of quality-control and process-refinement we expect from our application sources.

With that 'smell'  no longer the elephant in the room, lets dig into the pachyderm of aws devops and our serbive

