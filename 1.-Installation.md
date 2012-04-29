1. Download a copy of Xindi to your ColdFusion web root.
2. Create a datasource with the same name as your web root project folder.
3. Run the "_setup/setup.sql" SQL script against your database.
4. Open the Application.cfc file, locate the getConfig method and enter your custom settings.
5. That's it!

You'll be able to access Xindi's public facing site at [http://localhost/xindi/] (http://localhost/xindi/) and the content management system itself at [http://localhost/xindi/admin] (http://localhost/xindi/admin). The default username and password are 'admin'.