Asennus
** SQL Server Express** asennus tehdään latamalla asennusmediat osoitteesta https://www.microsoft.com/en-us/sql-server/sql-server-downloads ja valitsemalla vaihdoehdoksi SQL Server Express kohdasta Specialized Editions. 
Asennushakemisto: `C:\Program Files\Microsoft SQL Server\` (Instance root directory: Huom! se on alhaalla) instance_ asennuskerta. Ei voisi olla sama nimesta SQL server
Asennuskerran(Named instance:) nimi: `SQLExpress`
Asennuskerran ID (Instance ID:):`SQLEXPRESS`
Tuotantopalvelimella ei asennetaan NT Service.
Collation todella tärkeää.

Tietokantapalvelimen komponentit käyttävät oletuspalvelutilejä(service accounts):
Paina Collation => Customize => valitse Windows collation designator and sort order => Finnish-Swedish => merkitse Accent-sensitive
Database Engine: `Finnish Swedish CI_AS`
Next
merkitse Mixed Mode 
Enter password: Q2werty
Confirm password: Q2werty
SQL Server Administrator tunnus `sa` aktivoitu, salasana `Q2werty`.
Data Directories 
|Hakemisto|Polku|
|--|--|
Datahakemisto(User database directory)| C:\Program Files\Microsoft SQL Server\MSSQL16.SQLEXPRESS\MSSQL\Data
Transaktioloki (User database log directory)| C:\Program Files\Microsoft SQL Server\MSSQL16.SQLEXPRESS\MSSQL\Data
Varmuskopiot (Backup directory)| C:\Program Files\Microsoft SQL Server\MSSQL16.SQLEXPRESS\MSSQL\Backup

Asennuksen jälkeen tehdään palomuurisääntö, joka sallii liikkenteen TCP-portiin1433 kaikista verkoista (toimialue, yksityi)





