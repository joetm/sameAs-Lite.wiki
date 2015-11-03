---

## Create a sample data store

Here we describe how to set up a small sample data store you can use to check your sameAs Lite deployment.

### Populate MySQL with sample data

Create a file, create_mysql_db.sql, with SQL commands to create a database, user and password:

    create database testdb;
    create user 'testuser'@'127.0.0.1' identified by 'testpass';
    grant all privileges on *.* to 'testuser'@'127.0.0.1';
    flush privileges;

This corresponds to a test data store already specified in index.php.

Execute these SQL statements in MySQL:

    $ mysql -u root -p < create_mysql_db.sql

Create a file, create_mysql_table.sql, with SQL commands to create a table of sample data:

    use testdb;
    create table if not exists table1 (canon VARCHAR(256), symbol VARCHAR(256), PRIMARY KEY (symbol), INDEX(canon)) ENGINE = MYISAM;
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://www.wikidata.org/entity/Q23436");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://dbpedia.org/resource/Embra");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://data.nytimes.com/edinburgh_scotland_geo");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://sws.geonames.org/2650225/");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://data.ordnancesurvey.co.uk/id/50kGazetteer/81482");

    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://www.wikidata.org/entity/Q220966");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://dbpedia.org/resource/Soton");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://data.nytimes.com/southampton_england_geo");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://data.ordnancesurvey.co.uk/id/50kGazetteer/218013");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://sws.geonames.org/1831142/");

    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://www.wikidata.org/entity/Q6940372");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://dbpedia.org/resource/Manc");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://data.nytimes.com/manchester_england_geo");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://data.ordnancesurvey.co.uk/id/50kGazetteer/155254");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://sws.geonames.org/524894/");

Execute these SQL statements in MySQL:

    $ mysql -u root -p < create_mysql_table.sql 

### Populate SQLite with sample data

Create a file, create_sqlite_table.sql, with SQL commands to create a table of sample data:

    create table if not exists table1 (canon TEXT, symbol TEXT PRIMARY KEY) WITHOUT ROWID;
    create index if not exists table1_idx on table1 (canon);
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://www.wikidata.org/entity/Q23436");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://dbpedia.org/resource/Embra");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://data.nytimes.com/edinburgh_scotland_geo");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://sws.geonames.org/2650225/");
    insert into table1 values("http://www.wikidata.org/entity/Q23436", "http://data.ordnancesurvey.co.uk/id/50kGazetteer/81482");

    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://www.wikidata.org/entity/Q220966");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://dbpedia.org/resource/Soton");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://data.nytimes.com/southampton_england_geo");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://data.ordnancesurvey.co.uk/id/50kGazetteer/218013");
    insert into table1 values("http://www.wikidata.org/entity/Q220966", "http://sws.geonames.org/1831142/");

    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://www.wikidata.org/entity/Q6940372");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://dbpedia.org/resource/Manc");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://data.nytimes.com/manchester_england_geo");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://data.ordnancesurvey.co.uk/id/50kGazetteer/155254");
    insert into table1 values("http://www.wikidata.org/entity/Q6940372", "http://sws.geonames.org/524894/");

If using a version of SQLite older than 3.8.2 then remove the `WITHOUT ROWID` from the first statement.

Create a new directory:

    $ mkdir /var/databases

Execute these SQL statements in SQLite. If necessary, replace /var/databases/sameasdb.sq3 with a path and file name that is consistent with your file system.

    $ sqlite3 /var/databases/sameasdb.sq3 < create_sqlite_table.sql 

---

## Expose a data store

index.php specifies data stores. For each data store, there is both database management system information and user interface information. 

Database management system information includes:

* Connection URL e.g. 
  - mysql:host=127.0.0.1;port=3306;charset=utf8
  - sqlite:/var/databases/sameasdb.sq3
* Data store name - used for tables e.g. webdemo
* User e.g. testuser. Optional for databases that don't support users e.g. SQLite.
* Password e.g. testpass. Optional for databases that don't support users e.g. SQLite.
* Database name e.g. testdb. This may be empty for database management systems that only support a single database e.g. SQLite.

User interface information:

* Slug, or nickname e.g. VIAF. This must be unique within your sameAs Lite deployment.
* ShortName e.g. => VIAF
* FullName e.g. => Virtual International Authority File
* Contact e.g. => Joe Bloggs
* Email e.g. => Joe.Bloggs@acme.org

### Expose a MySQL data store

You can skip this step if using the sample MySQL data store.

Edit index.php and add a new entry for your MySQL database e.g.:

    $app->addDataset(
        new \SameAsLite\Store(
            'mysql:host=127.0.0.1;port=3306;charset=utf8',
            'table1',
            'testuser',
            'testpass',
            'testdb'
        ),
        array(
            'slug'      => 'test',
            'shortName' => 'Test Store',
            'fullName'  => 'Test store used for SameAs Lite development',
            'contact' => 'Joe Bloggs',
            'email'   => 'Joe.Bloggs@acme.org'
        )
    );

Update all the values to be consistent with your MySQL deployment.

Make sure the slug is unique. There should be no other data stores in index.php with the same slug.

### Expose an SQLite data store

Edit index.php and add a new entry for your SQLite database e.g.:

    $app->addDataset(
        new \SameAsLite\Store(
            'sqlite:/var/databases/sameasdb.sq3',
            'table1'
        ),
        array(
            'slug'      => 'testsqlite',
            'shortName' => 'Test SQLite Store',
            'fullName'  => 'Test SQLite store used for SameAs Lite development',
            'contact' => 'Joe Bloggs',
            'email'   => 'Joe.Bloggs@acme.org'
        )
    );

Update all the values to be consistent with your SQLite deployment.

The path specified in:

    'sqlite:/var/databases/sameasdb.sq3',

must be an absolute path to a directory. sameAs Lite will create the database file (e.g. sameasdb.sq3) if it does not already exist.

Make sure the slug is unique. There should be no other data stores in index.php with the same slug.

**Ubuntu 14.04**

Ensure that the Apache user, www-data, is able to read and write files in the directory which holds the database file. One way of doing this is to make www-data the owner of this directory e.g.:

    $ chown www-data:www-data /var/databases/

**Scientific Linux 7 / Fedora 21**

Ensure that the Apache user, apache, is able to read and write files in the directory which holds the database file. One way of doing this is to make apache the owner of this directory e.g.:

    $ chown apache:apache /var/databases/

Configure security settings to allow Apache services to read and write 
files in this directory:

    $ chcon -R -t httpd_user_rw_content_t /var/databases/
    $ chcon -R -t httpd_user_rw_content_t /var/databases/sameasdb.sq3

Check the configuration as follows:

    $ ls -Z /var/databases
    -rw-r--r--. apache apache unconfined_u:object_r:httpd_user_rw_content_t:s0 sameasdb.sq3
---

## Check a data store has been deployed

Visit http://127.0.0.1/sameas-lite/.

Click DATASETS. You should see the short name of your data store listed.

Visit http://127.0.0.1/sameas-lite/datasets/SLUG/status?_METHOD=GET&store=test, where SLUG is the slug associated with your data store. You should see a summary page like:

    Statistics for sameAs store TABLE:
    N    symbols
    M    bundles

For example, if using the MySQL or SQLite sample data stores then visit:

* MySQL, http://127.0.0.1/sameas-lite/datasets/test/status?_METHOD=GET&store=test
* SQLite, http://127.0.0.1/sameas-lite/datasets/testsqlite/status?_METHOD=GET&store=test 

You should see:

    Statistics for sameAs store table1:
    15   symbols
    3    bundles

**Troubleshooting - Can't connect to MySQL server on '127.0.0.1'**

If the user interface shows a message like:

    SQLSTATE[HY000] [2003] Can't connect to MySQL server on '127.0.0.1' (111)

then check:

* Database management system is running.
* index.php specifies a valid connection URL, database, username and password.
* For Scientific Linux 7 / Fedora 21 Apache services are allowed to connect to networked databases - you have run setsebool. See StackOverflow, [php can't connect to mysql with error 13 (but command line can)](http://stackoverflow.com/questions/4078205/php-cant-connect-to-mysql-with-error-13-but-command-line-can).

**Troubleshooting - Unable to to connect to mysql could not find driver**

If the user interface shows a message like:

    Unable to to connect to mysql
     could not find driver

then you need to install php5-mysql or php-mysql and also restart Apache. 

**Troubleshooting - Unable to to connect to sqlite**

If the user interface shows a message like:

    SQLSTATE[HY000] [14] unable to open database file

then check that:

* Apache user, www-data or apache, has read/write access to the directory holding the database file.
* For Fedora 21 and Scientific Linux 7, you set the security configuration using setcon.
* index.php specifies a valid directory and file path.

---

## Check the REST API

### List the canons

Run the following, where SLUG is the slug associated with your data store:

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/SLUG/canons

You should see a list of the canons in your data store. For example, for the MySQL and SQLite sample data stores:

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/test/canons
    ["http:\/\/www.wikidata.org\/entity\/Q220966","http:\/\/www.wikidata.org\/entity\/Q23436","http:\/\/www.wikidata.org\/entity\/Q6940372"]

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/testsqlite/canons
    ...

### List the URI pairs

Run the following, where SLUG is the slug associated with your data store:

    $ curl -H "Accept: text/csv" -X GET http://127.0.0.1/sameas-lite/datasets/SLUG/pairs

You should see a list of all the URI pairs in your data store. For example, for the MySQL and SQLite sample data stores: 

    $ curl -H "Accept: text/csv" -X GET http://127.0.0.1/sameas-lite/datasets/test/pairs
    canon,symbol
    http://www.wikidata.org/entity/Q220966,http://data.nytimes.com/southampton_england_geo
    http://www.wikidata.org/entity/Q220966,http://data.ordnancesurvey.co.uk/id/50kGazetteer/218013
    http://www.wikidata.org/entity/Q220966,http://dbpedia.org/resource/Soton
    http://www.wikidata.org/entity/Q220966,http://sws.geonames.org/1831142/
    http://www.wikidata.org/entity/Q220966,http://www.wikidata.org/entity/Q220966
    http://www.wikidata.org/entity/Q23436,http://data.nytimes.com/edinburgh_scotland_geo
    ...

    $ curl -H "Accept: text/csv" -X GET http://127.0.0.1/sameas-lite/datasets/testsqlite/pairs
    ...

### Search for URI pairs

Run the following, where SLUG is the slug associated with your data store, and PATTERN is a text fragment you know at least one of your URIs in your data store matches:

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/SLUG/canons

You should see an HTML page with a list of the matching URIs in your data store. For example, for the MySQL and SQLite sample data stores:

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/test/search/embra

    <ul>
        <li><a href="http://data.nytimes.com/edinburgh_scotland_geo">http://data.nytimes.com/edinburgh_scotland_geo</a></li>
        <li><a href="http://data.ordnancesurvey.co.uk/id/50kGazetteer/81482">http://data.ordnancesurvey.co.uk/id/50kGazetteer/81482</a></li>
        <li><a href="http://dbpedia.org/resource/Embra">http://dbpedia.org/resource/Embra</a></li>
        <li><a href="http://sws.geonames.org/2650225/">http://sws.geonames.org/2650225/</a></li>
        <li><a href="http://www.wikidata.org/entity/Q23436">http://www.wikidata.org/entity/Q23436</a></li>
    </ul>

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/testsqlite/search/embra
    ...

### Insert a URI pair

Run the following, where SLUG is the slug associated with your data store:

    $ curl -X PUT --user username:password http://127.0.0.1/sameas-lite/datasets/SLUG/pairs/a/b

Then list the canons:

    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/SLUG/canons

You should see 'a' listed in the canons. For example, for the MySQL and SQLite sample data stores:

    $ curl -X PUT --user username:password http://127.0.0.1/sameas-lite/datasets/test/pairs/a/b
    {"ok":"The pair (a, b) has been asserted"}
    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/test/canons
    ["a","http:\/\/www.wikidata.org\/entity\/Q23436","http:\/\/www.wikidata.org\/entity\/Q6940372","http:\/\/www.wikidata.org\/entity\/Q220966"]

    $ curl -X PUT --user username:password http://127.0.0.1/sameas-lite/datasets/testsqlite/pairs/a/b
    ...
    $ curl -X GET http://127.0.0.1/sameas-lite/datasets/testsqlite/canons
    ...

**Troubleshooting - General error: 8 attempt to write a readonly database**

If curl returns a document with a message like:

    <p>SQLSTATE[HY000]: General error: 8 attempt to write a readonly
    database</p><p><strong>/var/www/html/sameas-lite/src/Store.php</strong>
    &nbsp; +994</p><p>Please try returning to <a
    href="http://127.0.0.1/sameas-lite">the homepage</a>.</p> 

Or the user interface shows a message like:

    Failed to create Store with name table1
    sqlite: CREATE TABLE IF NOT EXISTS table1 (canon TEXT, symbol TEXT
    PRIMARY KEY); CREATE INDEX IF NOT EXISTS table1_idx ON table1
    (canon);SQLSTATE[HY000]: General error: 8 attempt to write a readonly
    database 

then check that:

* Apache user, www-data or apache, has read/write access to the directory holding the database file.
* For Fedora 21 and Scientific Linux 7, you set the security configuration using setcon.
* index.php specifies a valid directory and file path.