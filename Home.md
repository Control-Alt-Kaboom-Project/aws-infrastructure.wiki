# Control-Alt-Kaboom - Amazon Web Services

All AWS functionality that alt-kaboom utilizes is fully managed by Cloud-Formation. This is strictly enforced. Infrastructure As Code - a critical component of any devops strategy - allows for version-control, peer-review, testing and analysis, etc. By bringing it into the hands of developers with IDE's, GitHub and other tooling/services we effectively bring the infrastructure and services into the same wheel-house as our source code.

Its common to use Chef, Puppet or other similar applications to manage infrastructure provisioning and orchestration, with cloud-formation templates describing the resources it uses. This is too much for what is needed with the kaboom project at this time.  However there still is a need for something to augment cloudformatin with some of the tooling to make this process a lot more manageable.

## Enter [Sceptre](https://docs.sceptre-project.org/).

Sceptre is an un-opinionated cli-tool that augments raw cloud-formation templates with the functionality needed for our purposes. Simply put: it employs separation of logic and configuration from implementation, and grants an inherited reference of metadata to its components.  

> _**Dont Repeat Yourself. Check.**_


***


_ok, now we need to generate the templates and then reference them here for a description of what is going on._


- Note: its likely that we will remove this page as its not really serving teh purpose we inteded deployed here
- Gimme 2 days to figure out what the3 best plan is. so, C U Next Tuesday