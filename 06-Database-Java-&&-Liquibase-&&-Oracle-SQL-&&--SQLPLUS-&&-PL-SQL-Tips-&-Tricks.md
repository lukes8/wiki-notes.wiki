### Liquibase, DATABASECHANGELOG, changeset
```
changeset - table_name_desc_change.xml
DATABASECHANGELOG - this useful table is used to view all changes for particular table objects
We can very simple check what all operations were done under particular db objects.

For example:
we have new changeset with insert query for table STUDENT - changeset STUDENT_LUKE.xml
insert into student ('Luke', 'new student');
commit;

After liquibase is generated you can see something like this:
Changeset /table/STUDENT.xml::STUDENT_LUKE::luke ran succesfully

Useful command to list last db changes:
select * from databasechangelog order by dateexecuted asc, orderexecuted asc;

```



### When trigger some constraint exception from Oracle database side, DataIntegrityViolationException
```
You can handle some constraint exception with this try-catch block
Controller:
try {
   service.performSomethingOnDbSide();// throws ConstraintViolationException because the inserted data dont have primary key parent

} catch (DataIntegrityViolationException e) {
   e.printStack();
   throw new WrapCustomException();
}

Service:
@Transactional public void performSomethingOnDbSide() {}
```

### Useful script how to test connection with sql ping to tnsnames, what is oracle wallet
```
Oracle wallet is something where we have defined our certificates to connect to some SSL server for eg. we can use TCPS protocol that secures Oracle database by encrypting SSL and your server authentication.
The certificates can be put into TNS_ADMIN\..\oracle_wallet and then we need to configure ssl details within sqlora.net file 

Print path for where are located these files: tnsnames.ora, sqlnet.ora
echo %TNS_ADMIN%
C\Users\<your-user>\network\admin

This should try to ping to specific tnsnames you enter
tnsping <TNSNAMES>
```

### Useful init script to adjust output of sqlplus before start
> **Info**: you need to create login.sql script (with below code) inside default $SQLPATH folder for eg. C:\sqlplus\sqlpath
>
> **Tip**: you can place next scripts inside same folder and hit them in sqlplus terminal for eg. @my-custom-script.sql 

```
REM print out anything when we log in
set termout off

REM DBMS_OUTPUT.PUT_LINE set on and as big as possible
set serveroutput on size 1000000 format wrapped

REM column width
column object_name format a30
column segment_name format a30
column file_name format a40
column name format a30
column file_name format a30
column what format a30 word_wrapped
column plan_plus-exp format a100

column start_date format a30
column end_date format a30
column status format 99999
column description format a30

REM removing training blanks from spool
set trimspool on

REM default to 80 for LONG or CLOB
set long 5000

REM default widht at which sqlplus wraps out
set linesize 1000

REM default print column heading every 14 lines
set pagesize 9999

REM signature
column global_name new_value gname
set termout off
define sql_prompt=idle
column user_sid new_value sql_prompt
select lower(user) || '@' || lower('&_CONNECT_IDENTIFIER') user_sid from dual;
set sqlprompt '&sql_prompt>'

REM sqlplus can now print to the screen
set termout on


set history on
define_editor=vi

@sqlplus-set-role-admin.sql

alter SESSION set NLS_DATE_FORMAT = 'DD-MM-YYYY HH24:MI:SS';


select 'login.sql executed. Sqlplus is now prepared' as INFO from dual;
```

### How to set custom Datetime format via session 
```
With this you can see all date columns in this format (sqlplus)
alter SESSION set NLS_DATE_FORMAT = 'DD-MM-YYYY HH24:MI:SS';

```

### Work with date, sysdate, trunc, to_char, and how to compare data
```
It returns rows that are older than max 10 minutes with status 3
select * from download_report where status = 3 and start_date >= sysdate-10/1440 order by uuid;

Returns rows that are current in today's date
select * from download_report where trunc(start_date, 'DD') = trunc(sysdate, 'DD') order by uuid;

Returns current date that is 120 seconds before, since there are 86400 seconds in a day
select to_char(sysdate-120/86400, 'HH:MI:SS') from dual;

Returns current date that is 10 minutes before, since there are 1440 minutes in a day
select to_char(sysdate-10/1440, 'HH:MI:SS') from dual;


```

### Useful SQLPLUS commands - login.sql, setrole security, last command, spool
```
#The login.sql script is used as startup script before sql session
and with this keepying in mind you can also call some other scripts from this file for eg.
@set-admin-role.sql
@set-spool-setup.sql
@set-basic-setup.sql

#Set role security
You can have on db lvl different roles. For eg. lets imagine that we have one table with data called TableA. A standard user can access to this table and view only specific data for his basic role. But when we are going to query this table with administrator user then we can view much more specific data.
So in such case we have this kind of table that provides data based on privilegies.
So for eg. admin user can view all data but an user only small part of data.

This can be caused by this query in PL/SQL. This is kind of security that holds our data as much private as we want.
DBMS_SESSIONS.SET_ROLE 

#Last command from sqlplus can be kept by ;

#When you want to spool query results into file then you can use
set serveroutput off
set echo off
set feed only
set timing on
cl scr

spool c:\temp\out.log
select * from dual;
set feed on
select * from dual;
spool off
```

### Useful SQLPLUS commands - history, ed, SQLPATH, login.sql, editor vi
```
You can enable history to be kept during sqlplus usage
set history on

You can show list of commands
history

You can run first command from history
history 1 run

You can pass arg when script calling, you you will be prompt
select * from table where id = &1

How to call script from sqlplus
@script-custom.sql

When you define user environment variable SQLPATH, then you can place your login.sql startup script into this path.
After that anytime when an user open new session then this script is used before startup
login.sql
echo $SQLPATH 

If you want to get last command or modify it you can use ed command that open your default text editor
ed

You can also change the default editor like this
define_editor=vi

To repeat last command just use this one command
/
```


### How to Find All References to an Oracle Table 
```
select table_name, constraint_name, status, owner
from all_constraints
where r_owner = :r_owner
and constraint_type = 'R'
and r_constraint_name in
 (
   select constraint_name from all_constraints
   where constraint_type in ('P', 'U')
   and table_name = :r_table_name
   and owner = :r_owner
 )
order by table_name, constraint_name
```

### Different between CallableStatement and PreparedStatement
CallableStatement interface is used to call the stored procedures and functions. 
PreparedStatement interface is used to call any DML database operation ie. insert, select, delete, etc.
PreparedStatement example
```
        // Connection to your database
        Connection con = DriverManager.getConnection();
 
        // Query which needs parameters
        String query
            = "Select * from students where age> ? and name = ?";
 
        // Prepare Statement
        PreparedStatement myStmt
            = con.prepareStatement(query);
 
        // Set Parameters
        myStmt.setInt(1, 20);
        myStmt.setStrin(2, 'Prateek');
 
        // Execute SQL query
        ResultSet myRs = myStmt.executeQuery();
 
        System.out.println('Age      Name');
 
        // Display function to show the Resultset
        while (myRs.next()) {
            String Name = rs.getString("name");
            int age = rs.getInt("age");
            System.out.println(Name + "     " + age);
        }
 
        // Close the connection
        con.close();
```

CallableStatement example
```
//Creating CallableStatement object 
CallableStatement GFG = con.prepareCall("{call anyProcedure(?, ?, ?)}");
 
//Use GFG.setter() methods to pass IN parameters
 
//Use GFG.registerOutParameter() method to register OUT parameters
 
//Executing the CallableStatement
 GFG.execute();
 
//Use GFG.getter() methods to retrieve the result 
```

### Hibernate dynamic mapping, @Formula
When you want to map some view from database and you also want to fetch some calculated data within columns, you can use trick with @Formula 
```
@Entity
public class Employee implements Serializable {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    private long grossIncome;

    private int taxInPercents;

    @Formula("grossIncome * taxInPercents / 100")
    private long tax;

}
```

Another example
```
@Formula("PRICE*1.155")
private float finalPrice;

@Formula("(select min(o.creation_date) from Orders o where o.customer_id = id)")
private Date firstOrderDate;


@Entity
public class Employee implements Serializable {
    private Long id;
    private Double value;
    private Double value2;

    @Formula("VALUE1 / (select sum(a.VALUE) from employee_table a where a.id = id) * (select sum(a.VALUE2) from employee_table a where a.id = id)")
    private Double calculatedValue;

}
```

Useful resource: https://www.baeldung.com/hibernate-dynamic-mapping