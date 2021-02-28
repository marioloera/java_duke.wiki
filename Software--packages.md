# Software/Accounts needed:

-	Microsoft Outlook
-	[Microsoft Teams](https://www.microsoft.com/en-us/microsoft-365/microsoft-teams/download-app)
-	[Slack](https://slack.com/intl/en-se/downloads/windows)
-	[Big Query](https://console.cloud.google.com/bigquery?project=lendifyde1000&supportedpurview=project)
-	[Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
-	[Azure Data Factory](https://adf.azure.com/datafactories)
-	[Python  v3.8.7](https://www.python.org/downloads/)
o	python packages:
o	python -m pip install --upgrade pip
o	pip install pandas
o	pip install pyodbc
o	pip install pydata_google_auth
o	pip install google-cloud-bigquery
o	pip install pyarrow


-	[VPN](https://jcesweden.sharepoint.com/:b:/s/all/EWiopSDq-i1JlPJJQBoguwcBR4zHBM4USbn31AiFDUh5kg?e=G98ihg)
-	Code editor (i.e [Visual Studio Code](https://code.visualstudio.com/download) )
-	Or any code editor of your preference
-	[Git-scm](https://git-scm.com/downloads)
-	[Microsoft OneDrive](https://www.microsoft.com/en-us/microsoft-365/onedrive/download)
-	[Microsoft SQL Server Management Studio](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15)

Instructions to set up Microsoft SQL Server Management Studio:

1.	Download Microsoft SQL Server Management Studio
Connection to export data (not live)
Connect to the database:
Server name:
po4ncqs1n2.database.windows.net
lendifyprod.database.windows.net
Authentication: Azure Active Directory – Universal with MFA
User name: Lendify email address
In the tab ‘Additional Connection Parameters’ write ApplicationIntent=ReadOnly
2.	Slack: go to lendify-team.slack.com and create a new account using Lendify email address
3.	Google cloud: login with Lendify email address, data is in BigQuery.

In Python: 
username = 'yyyy@lendify.se'
password = ‘'
server = 'po4ncqs1n2.database.windows.net'
database = 'Export'
driver = 'ODBC Driver 17 for SQL Server'
appintent = 'ReadOnly'
auth = 'ActiveDirectoryPassword'

def az_connect_read(username,password,server,database,driver,appintent, auth):
    engn=pyodbc.connect(
                r'DRIVER={'+driver+'};'
                r'SERVER='+server+';'
                r'DATABASE='+database+';'
                r'UID='+username+';'
                r'PWD='+password+';'
                r'ApplicationIntent='+appintent+';'
                r'Authentication='+auth+''
                )
    return engn





# Other information:

-	Vacation: [IT Vacation 2021](https://jcesweden.sharepoint.com/:x:/r/sites/dev/_layouts/15/Doc.aspx?sourcedoc=%7B58C272EB-C3A1-4DFB-866D-242962D51C6C%7D&file=IT%20Vacation%202021.xlsx&action=default&mobileredirect=true&wdLOR=c6E3DD8EF-9D55-48E9-BC54-93E36F600582&cid=5f1b3e72-c043-4ea2-bcf3-f999265182b9)
 
-	[Toggl time reporting instruction](https://jcesweden.sharepoint.com/:w:/r/sites/dev/_layouts/15/Doc.aspx?sourcedoc=%7B1E27D643-DD6E-451E-A0B0-2873F025D165%7D&file=Toggl%20time%20reporting%20instruction.docx&action=default&mobileredirect=true&wdLOR=c478AE5AF-3696-48AD-8195-B16C2884C70B&cid=1fe75f5c-579a-4d6b-bbad-b501cd2b85a3)
 
-	Data team daily meeting at 09.15

