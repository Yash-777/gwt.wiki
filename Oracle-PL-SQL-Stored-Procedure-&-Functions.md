
#### [Overview of PL/SQL](https://docs.oracle.com/cd/B28359_01/appdev.111/b28370/overview.htm#CJAHAGEF)

PL/SQL, the Oracle procedural extension of SQL, is a completely portable, high-performance transaction-processing language. 

| PL/SQL Boosts Performance |
| :--: |
| ![](https://docs.oracle.com/cd/B28359_01/appdev.111/b28370/img/lnpls005.gif) |

#### [Stored Procedures and Functions](https://docs.oracle.com/cd/B25329_01/doc/appdev.102/b25108/xedev_programs.htm)

Stored procedures and functions (subprograms) can be compiled and stored in an Oracle Database XE, ready to be executed. Once compiled, it is a schema object known as a stored procedure or stored function, which can be referenced or called any number of times by multiple applications connected to Oracle Database XE. Both stored procedures and functions can accept parameters when they are executed (called). To execute a stored procedure or function, you only need to include its object name.

#### [Oracle-Specific APIs](https://docs.oracle.com/cd/B28359_01/java.111/b31224/oraint.htm#BABBGDFA)

```java
String schemaName = conn.getSchema();

// PROCEDURE MY_PROCEDURE(param1 IN VARCHAR2, param2 IN NUMBER, paramout IN OUT VARCHAR2);

String procedureCall = "MY_PAKAGE.MY_PROCEDURE(?,?,?,?); ";
String prcodureQuery = " begin "+ schemaName +"."+ procedureCall + " end;";

OracleCallableStatement procedure = (OracleCallableStatement) con.prepareCall( prcodureQuery );
procedure.setString(1, param1_Value);
procedure.setInteger(2, param2_Value);

procedure.registerOutParameter(3, OracleTypes.VARCHAR);
procedure.registerOutParameter(4, OracleTypes.VARCHAR);
procedure.execute();

// Same index as registerOutParameter index.
String returnCode = procedure.getString(3);
String returnMessage = procedure.getString(4);
```

```java
// FUNCTION MY_FUNCTION_NAME(par1 IN VARCHAR2, par2 IN NUMBER DEFAULT NULL)  RETURN VARCHAR2
String functionCall = "";
String functionQuery = "begin ? := " + functionSql + " end";

CallableStatement function = con.prepareCall( functionQuery );
function.registerOutParameter(1, OracleTypes.VARCHAR); // Setting Return Type
function.setDouble(2, param1_Value); // Function Parameters
function.execute();

// Same index as registerOutParameter index.
String returnMessageFunction = function.getString(1);
```

Stored Procedure vs Functions: [Key Differences](https://www.guru99.com/subprograms-procedures-functions-pl-sql.html)

| Procedure | Function |
| :-- | :-- |
| Used mainly to a execute certain process | Used mainly to perform some calculation |
| Cannot call in SELECT statement | A Function that contains no DML statements can be called in SELECT statement |
| Use OUT parameter to return the value | Use RETURN to return the value |
| It is not mandatory to return the value | It is mandatory to return the value |
| RETURN will simply exit the control from subprogram. | RETURN will exit the control from subprogram and also returns the value |
| Return datatype will not be specified at the time of creation | Return datatype is mandatory at the time of creation |

> `Oracle.sql.Array` Object as parameter to **procedure**. [PL/SQL Collections and Records](https://docs.oracle.com/database/121/LNPLS/composites.htm#LNPLS005)
 * [IBM Procedure Example to calculate sum of array and return result](https://www.ibm.com/support/knowledgecenter/SSEPGG_9.8.0/com.ibm.db2.luw.apdv.sqlpl.doc/doc/c0052894.html)
 * Orcale [How to calculate two dimentional array in PL/SQL](https://asktom.oracle.com/pls/apex/f?p=100:11:0::::P11_QUESTION_ID:1590072200346072510)

[Below Example code](https://stackoverflow.com/a/7880523/5081877)
```java
// array sample (using a stored procedure to sum two or more numbers)
Connection connection = dataSource.getConnection(username,password);
ArrayDescriptor desc = ArrayDescriptor.createDescriptor(schemaName + "." + arrayType, connection);

// first ? is the array, second ? is the result via out parameter
String sql = "call sum_numbers(?,?)";
CallableStatement cs = connection.prepareCall(sql);

String[] args = {"5","15","25","35"}; // what to sum
Array array = new oracle.sql.ARRAY(desc, connection, args);

cs.setArray(1, array);
cs.registerOutParameter(2, Types.INTEGER);
cs.execute();
int result = cs.getInt(2);
cs.close();
```

----

#### Oracle [CLOB](https://docs.oracle.com/javadb/10.10.1.2/ref/rrefclob.html) as String

Example form [Stackoverflow post](https://stackoverflow.com/a/51614112/5081877) of [java.sql.Clob](https://docs.oracle.com/database/121/JAJDB/oracle/sql/CLOB.html)

```java
public String getCLOB_As_String(oracle.sql.CLOB clob) {
    String clobContent = "";
    try {
        java.io.Reader reader = clob.getCharacterStream();
        StringWriter writer = new java.io.StringWriter();
        org.apache.commons.io.IOUtils.copy(reader, writer);
        clobContent = writer.toString();
    } catch(Exception e) {
        
    }
    return clobContent;
}
```

---

#### CSS
 * This [text will blink twice every 5 seconds](https://stackoverflow.com/a/48826299/5081877)
 * Text with [different colors](https://stackoverflow.com/q/23569441/5081877)