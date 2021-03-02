# Software/Accounts needed:

-       [Google SDL](https://cloud.google.com/sdk/docs/install)
-	Microsoft Outlook
-	[Microsoft Teams](https://www.microsoft.com/en-us/microsoft-365/microsoft-teams/download-app)
-	[Slack](https://slack.com/intl/en-se/downloads/windows)
-	[Big Query](https://console.cloud.google.com/bigquery?project=lendifyde1000&supportedpurview=project)
-	[Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
-	[Azure Data Factory](https://adf.azure.com/datafactories)
-	[Python  v3.8.7](https://www.python.org/downloads/)

    python packages:

        python -m pip install --upgrade pip
        pip install pandas
        pip install pyodbc
        pip install pydata_google_auth
        pip install google-cloud-bigquery
        pip install pyarrow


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


