# Using openMINDS MATLAB to interact with the Knowledge Graph

openMINDS is a metadata framework for linked data. The framework comprises:
* [Schema specifications](https://openminds.docs.om-i.org/en/latest/schema_specifications.html) for multiple, interlocked metadata models
* [Instance libraries](https://openminds.docs.om-i.org/en/latest/instance_libraries.html) for serviceable, well-defined terms and constructs
* [Supportive tooling](https://openminds.docs.om-i.org/en/latest/shared/supportive_tooling.html) for handling openMINDS in Python or MATLAB

To generally learn more about the openMINDS metadata framework please go to ➡️ [ReadTheDocs](https://openminds-documentation.readthedocs.io/).
There you can explore the openMINDS ➡️ [schema specifications](https://openminds-documentation.readthedocs.io/en/latest/schema_specifications.html), ➡️ [instance libraries](https://openminds-documentation.readthedocs.io/en/latest/instance_libraries.html), and more.


## Requirements
- [openMINDS-MATLAB](https://github.com/openMetadataInitiative/openMINDS_MATLAB)
- [EBRAINS_MATLAB](https://github.com/ehennestad/EBRAINS-MATLAB)
- fairgraph
- [ebrains-kg-core](https://pypi.org/project/ebrains-kg-core/)

## Installation
- Install openMINDS_MATLAB
- Clone EBRAINS_MATLAB
- Install `fairgraph` and `ebrains-kg-core` in MATLAB's python environment, for example using MatBox (matbox.py.pipInstall)
Might need to restart matlab, if fairgraph complains that kg_core is not available.

## Getting Started
``` matlab
kgCollection = ebrains.kg.KGCollection()

% Retrieve an array of Persons:
kgCollection.downloadRemoteInstances("Person")
```

Create a dataset collection
``` matlab
id = "4016ea85-aa19-470b-98b2-28448873ba03";
id = "2b5e1b5d-68ac-49c2-9189-33277dd471ec";
ds = ebrains.kg.DatasetCollection(id)
```

## Developer Notes
When using fairgraph, make sure that `use_cache=false` if metadata is edited in KG