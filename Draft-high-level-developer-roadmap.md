# Draft high level developer roadmap

## Release first version of the portal
- Icons (https://github.com/CONP-PCNO/conp-dataset/issues/116)
- Datasets documentation is clean
- Fix download bugs if there are any
- [X] Fix interface bugs (https://github.com/CONP-PCNO/conp-portal/issues/126)
- Datalad download documentation
- Ethics + data usage agreement
- DATS model validator with required fields
- Mechanism for feedback

## Add the restricted access datasets 
- Prevent-AD
- BrainCode datasets
- Requires login with institutional API ORCID

## Add the capacity of having sub-datasets
- we have a use case with the derived data from big brain reconstructed ... 
- portal should show "derived datasets" (ie subdataset): Only the first level (and then recursive) or linking to external page.
- DATS model should specify that there is one or more dataset (should be possible since DATS schema can contain DATS schema)

## Dataset upload mechanism
- Test Zenodo crawler
- good documentation on how to upload a dataset

## DATS 
- Implement a GUI for creating DATS models
- Add authentication policies (see https://github.com/CONP-PCNO/conp-portal/wiki/Authentication-and-Authorization-Policies)

## FRDR link
- capacity to link to an FRDR datasets
- capacity to add documentation to a dataset

## Next portal releases
- Use Nexus as search engine (feasibility to be discussed)
- Implement direct data download through portal (see https://github.com/CONP-PCNO/conp-portal/wiki/Data-download-mechanism-from-CONP-portal)