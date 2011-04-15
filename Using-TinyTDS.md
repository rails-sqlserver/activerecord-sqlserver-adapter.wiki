* Does this mean ODBC of any sort is no longer required? Yes! Only having FreeTDS is required.

* Make sure you have FreeTDS compiled with iconv support or you will have issue using other encodings.

* If moving from ODBC, make sure to specify a :database option. Especially if your user does not have a default database.

* Make sure to set "tds version" to 8.0 in your freetds.conf. To find out where this is for the system wide configuration, use "tsql -C" to find out where it is. Other possible locations include your ~/.freetds.conf. IMPORTANT: If you do not do this, it is very likely that all your primary key will be wrong! In most case the id column will be assigned a value of 19 for every insert.

* You must include a :dataserver option. This name matches what is in freetds.conf. Unlike ODBC, there is no way to avoid a 1-to-1 mapping of this name, akin to a DSN'less configuration.

* Remove any "client charset" stuff from your freetds.conf file, even if it lines up with the one you want to use. We have reports it can cause issues.

* Example database.yml file. The "mode: dblib" is optional in both the latest 2.x/3.x version as DBLIB is now the default connection mode. The "azure: true" is only needed when connecting to SQL Azure.

      development:
        adapter: sqlserver
        mode: dblib
        dataserver: sql2008ds # Can be name from freetds.conf, host or instance like 'localhost\SQLEXPRESS'
        host: mydb.net # Used if dataserver is blank.
        port: 1433 # Use if diffferent than default 1433. Only used with host option.
        database: myapp_development
        username: sa
        password: secret
        timeout: 5000
        azure: true

* So putting this all together, if you have a database at mydb.net, this should be all you need in database.yml since :dblib is the default connection mode now.

      development:
        adapter: sqlserver
        host: mydb.net
        database: myapp_development
        username: sa
        password: secret

* TinyTDS is the first connection mode that correctly uses the :timeout option in database.yml. Double check and make sure it is what you want. Also remember 5000 == 5 seconds. TinyTDS only supports whole number timeouts and does the conversion for you. REMEMBER to take the timeout option out of freetds.conf file. We have found it causes issues there.

* In a production environment, it is common to run your application process under another user like www or apache. This user will need to find your freetds.conf file or TinyTDS will not connect. There are a few ways of doing this. First try setting a FREETDS environment variable in apache to the path of your freetds.conf. Another way is to make sure you freetds.conf is in a standard search directory like /usr/local/etc. This page sums up all of your options. http://www.freetds.org/userguide/freetdsconf.htm

* If you receive DBDATEREC compile errors, it is because your FreeTDS is compiled with the --enable-msdblib which is a very old option that only specifies a default client build setting. No worries though, the latest 4.2 of TinyTDS defines its own client settings and will now always compile correctly no matter what options FreeTDS was configured with.