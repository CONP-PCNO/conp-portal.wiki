# Data download mechanism from CONP portal

This draft specifies a data download mechanism from the CONP portal. This mechanism would be an alternate to using the DataLad client in situations where it cannot be easily used. 

## Proposed download workflow

The following download workflow is proposed:
1. User clicks on dataset download link
2. Browser queries the server for list of URLs in the dataset
3. Server uses DataLad/git-annex to retrieve the list of URLs associated with the dataset files. As this operation might take some time, the use of a caching mechanism is suggested
4. Client downloads the URLs returned by the server

This workflow has the following desirable properties compared to a centralized solution where the portal would download all the data and serve it to the users:
1. No network performance bottleneck in the portal
2. No need for extensive data storage in the portal
3. No need to store user credentials in the portal
4. Possibility to track downloads in the portal

The following challenges were identified:
1. We should make sure that the URLs associated with the data files use a protocol that can be accessible by a browser. It is proposed to agree on a list of protocols (e.g., http, ftp, grid FTP, s3) that the dataset can use, and to specify the list of protocols used in the DATS model.
2. Cross domain data access might be tricky from the browser.
In case these challenges cannot be addressed, a thick client could be developed to enable data download from the user's workstation, similar to the HCP downloader.

## Next actions
- [ ] Get feedback from CONP developers
- [ ] Get feedback from DataLad developers
- [ ] Get feedback and approval from TSC
In case these challenges cannot be overcome, 