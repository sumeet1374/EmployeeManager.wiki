How to setup application

1) Publish .Net app to some folder
2) Build angular app using ng build --prod
3) Copy dist\employee-app folder to .Net app published folder.
3) Install IIS on windows machine
4) Prepare IIS to host ASP.NET core application. Refer https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-3.1 
5) Create new web site pointing to published folder.
6) Create SQL server database "EmployeeManager".
7) Run the script provided in the database folder against the created database.
8) Change connection string in appSettings.json pointing to the database that is created.
9) Restart the IIS and check the application. Hopefully it should be working fine.

