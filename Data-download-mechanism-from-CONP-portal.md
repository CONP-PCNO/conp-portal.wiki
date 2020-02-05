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

Technical notes:
1. Downloading multiple files from the browser requires the use of web-workers.
2. Cross domain data access requires that the data server authorizes cross-domain queries. This will have to be configured in data providers. 
3. We should make sure that the URLs associated with the data files use a protocol that can be accessible by a browser. It is proposed to agree on a list of protocols (e.g., http, ftp, grid FTP, s3) that the dataset can use, and to specify the list of protocols used in the DATS model.
4. The user should be warned about the size of the dataset when it's too big. Size can be obtained from the DATS model.
5. The browser should group files in an archive when there are many
6. User should be able to select/download only a subset of the files
7. If storage space is available, the portal could cache some files on the server and serve them directly
8. Downloader could send a download confirmation and summary to the portal for tracking purposes

## Next actions
- [x] Get feedback from CONP developers. Discussed at the Jan 15 meeting. Added technical notes following that meeting.
- [x] Get feedback from DataLad developers. Suggestion: look how OpenNeuro does it:
  - https://github.com/OpenNeuroOrg/openneuro/blob/eff90d7e7fd61b858d43d8f2c73918eff0a32ac4/packages/openneuro-app/src/scripts/datalad/download/download-dataset.jsx
  - https://github.com/OpenNeuroOrg/openneuro/blob/db32c348b991aa3b4e98c88bb51d5c9ffc084019/packages/openneuro-app/src/scripts/datalad/download/download-sw.js#L59:30
- [x] Get feedback and approval from TSC (discussed at Feb 3rd, 2020 meeting)