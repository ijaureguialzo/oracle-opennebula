# oracle-opennebula

Servidor de base de datos con Oracle Linux 8 y Oracle Database 21c.

## Cambio de contraseña del usuario SYS

Acceder por SSH con el usuario `oracle`:

```shell
ssh oracle@IP_SERVIDOR
```

o

```shell
make ssh
```

Conectar con SQL*Plus:

```shell
sqlplus / as sysdba
```

Cambiar la contraseña:

```sql
alter
user sys identified by "12345Abcde";
```

## Datos de la instalación

- SID: `ORCLCDB`
- Servicio: `ORCLPDB1`

## JDBC

- Cadena de conexión: `jdbc:oracle:thin:@IP_SERVIDOR:1521/ORCLPDB1`

## Referencias

- [Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/21/ladbi/preface.html)
- [Oracle Database 21c installation on Oracle Linux 8 and connect with SQL Developer](https://dev.to/chittrmahto/oracle-database-21c-installation-on-oracle-linux-8-and-connect-with-sql-developer-26gc)
- [Oracle Database Software Downloads](https://www.oracle.com/database/technologies/oracle-database-software-downloads.html#db_ee)
- [Google Drive raw data?](https://stackoverflow.com/questions/24834877/google-drive-raw-data)
- [Automatic Startup and Shutdown](https://docs.oracle.com/en/database/oracle/oracle-database/21/ntqrf/automatic-startup-and-shutdown.html)
- [How to autostart the ORCLCDB sample DB on Oracle Linux 8.5](https://www.mybijourney.com/how-to-autostart-the-orclcdb-sample-db-on-oracle-linux-8-5/)
- [Oracle CDB y PDB](https://es.stackoverflow.com/a/291841)
- [How to set Oracle Pluggable Database Automatic startup with Container](https://www.funoracleapps.com/2023/07/how-to-set-oracle-pluggable-database.html)
