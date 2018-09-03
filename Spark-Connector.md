# 1. Introduction

Spark Connector module helps connect Apache Spark big data processing engine with Hyperledger Fabric for data analysis.

It can currently query from channel's ledger and can insert data into world state. These operations can be done with the help of _FabricSpark_ object provided by the connector.

# 2. Ledger Querying

Data can be queried using _load_ method of _FabricSpark_ object.

```
import com.impetus.blkch.spark.connector.rdd.ReadConf
import org.apache.spark.sql.fabric.FabricSpark
import FabricSpark.implicits._

Class.forName("com.impetus.fabric.jdbc.FabricDriver")
val readConf = ReadConf(Some(4), None, "Select * from transaction_action where block_no <= 10") // ReadConf provides configuration for reading data from Fabric
val dataframe = FabricSpark.load(spark, readConf, Map("spark.fabric.configpath" -> "<Config Path>", "spark.fabric.username" -> "<Username>", "spark.fabric.password" -> "<Secret>"))
```

---
**NOTE**

spark.fabric.* properties in the above section of code can also be provided as --conf parameters in spark-submit job by using overloaded _load_ method.

---

# 3. Inserting into World State

Contents of dataframe can be directly inserted into World State using _save_ method of _FabricSpark_ object.

```
import com.impetus.fabric.spark.connector.rdd.WriteConf
import org.apache.spark.sql.fabric.FabricSpark
import FabricSpark.implicits._

Class.forName("com.impetus.fabric.jdbc.FabricDriver")
val writeConf = WriteConf("assetchain", "iPostUsers") // WriteConf provides chaincode details using which data will be inserted
FabricSpark.save(dataframe, writeConf, Map("spark.fabric.configpath" -> "<Config Path>", "spark.fabric.username" -> "<Username>", "spark.fabric.password" -> "<Secret>"))
```

---
**NOTE**

spark.fabric.* properties in the above section of code can also be provided as --conf parameters in spark-submit job by using overloaded _save_ method.

---