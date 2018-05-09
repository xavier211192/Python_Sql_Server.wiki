# Welcome to the Python_Sql_Server wiki!

## Steps to Create a DSN on Windows 7/10

1. Select Start>>Administrative Tools>>ODBC Data Sources(64-bit)
2. You must see something like below image
![No Image](https://github.com/xavier211192/Python_Sql_Server/blob/master/images/dsn1.PNG)

3. Click on Add
![](https://github.com/xavier211192/Python_Sql_Server/blob/master/images/dsn2.PNG)
4. Provide a dsn name and add provide your SQL Server name.
If you do not know the server name go to SQL Server and in a new query window execute following script<br>
``Select @@SERVERNAME``
this will give you the server name copy paste it the window as shown below
![](https://github.com/xavier211192/Python_Sql_Server/blob/master/images/dsn3.PNG)
5. You can change the authentication method; but I prefer to leave it at default as below.
![](https://github.com/xavier211192/Python_Sql_Server/blob/master/images/dsn4.PNG)
6. You can also change the default database; I choose not to select any; by default it is master database
![](https://github.com/xavier211192/Python_Sql_Server/blob/master/images/dsn5.PNG)
7. Move forward and click finish you should be able to see the dsn created as shown below which you will use in your python code.
![](https://github.com/xavier211192/Python_Sql_Server/blob/master/images/dsn6.PNG)
