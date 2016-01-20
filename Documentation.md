The app does its magic through the ORCID and Zenodo APIs.

When clicking “Publish on Zenodo” :

 * ownCloud will redirect to
https://orcid.org/oauth/authorize?...&client_id=xxxx-xxxx-xxxx-3xxxx&redirect_uri=https://zenodo.org/
oauth/authorized/orcid/&scope=/authenticate&state=https://*owncloud*/index.php/apps/files_zenodo?
datatoken=...
 * orcid.org will ask to log in or create account, then redirect to
https://zenodo.org/oauth/authorized/orcid/&scope=/authenticate&state=https://*owncloud*/index.php/
apps/files_zenodo?datatoken=...
 * zenodo.org will match with, ask to log in or create account, and
redirect to
https://*owncloud*/index.php/apps/files_zenodo?datatoken=...&token=...
 * ownCloud will then use this token to upload to zenodo.org