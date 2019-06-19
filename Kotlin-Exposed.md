# kotlin Exposed

https://github.com/JetBrains/Exposed

Exposed is a prototype for a lightweight SQL library written over JDBC driver for Kotlin language.

It does have two layers of database access: 
- DSL Api ( typesafe SQL wrapping DSL )
- DAO Api ( lightweight data access objects )

## DataBase and DataSource
### 지원 Database

- PostgreSQL
- MySQL
- Oracle
- SQLite
- H2
- SQL Server

### Connection 설정 및 기본 문법

- Connection

```
object DbSettings {
   val db by lazy { 
       Database.connect(...)
   }
}
```

- SQL statements 구문은 transaction 안에 구현

```
transaction {
    addLogger(StdOutSqlLogger) // DB 호출 로그

    // Statements here
}
```

## DSL Api
The DSL (Domain Specific Language) API of Exposed, is similar to actual SQL statements with type safety that Kotlin offers.

https://github.com/JetBrains/Exposed/wiki/DSL

## DAO Api
The DAO (Data Access Object) API of Exposed, is similar to ORM frameworks like Hibernate with a Kotlin-specific API.

https://github.com/JetBrains/Exposed/wiki/DAO

## Native Query

```
fun <T:Any> String.execAndMap(transform : (ResultSet) -> T) : List<T> {
     val result = arrayListOf<T>()
     TransactionManager.current().exec(this) { rs ->
          while (rs.next()) {
               result += transform(rs)
          }
     }
     return result
}

"select u.name, c.name from user u inner join city c where blah blah".execAndMap { rs ->
    rs.getString("u.name") to rs.getString("c.name") 
}
```

## Transaction
TRANSACTION_REPEATABLE_READ: The default setting for Exposed transactions

```
transaction (Connection.TRANSACTION_SERIALIZABLE, 2) {
    // DSL/DAO operations go here
}
```

```
/ Your connection properties here
Database.connect("jdbc:sqlite:my.db", "org.sqlite.JDBC")
TransactionManager.manager.defaultIsolationLevel = Connection.TRANSACTION_SERIALIZABLE // Or Connection.TRANSACTION_READ_UNCOMMITTED
```

#### Coroutines
```
runBlocking {
    transaction {    
        SchemaUtils.create(FooTable) // Table will be created on a current thread
    
        suspendedTransaction {
            FooTable.insert { it[id] = 1 } // This insert will be also executed on a current thread 
    
            launch(Dispatchers.Default) {
                suspendedTransaction {
                    val id = FooTable.select { FooTable.id eq 1 }.single()()[FooTable.id] // This select will be executed on some thread from Default dispatcher using the same transaction
                }
            }
        }
    
        val result = suspendedTransaction(Dispatchers.IO) {
            FooTable.select { FooTable.id eq 1 }.single()[H2Tests.Testing.id] // This select will be executed on some thread from IO dispatcher using the same transaction
        }
    }
}
```