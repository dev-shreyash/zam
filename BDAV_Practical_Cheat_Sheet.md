# BDAV Practical Exam: Complete Master Cheat Sheet

## Phase 0: The Failsafe Environment Setup
**Do this before looking at the question paper.**
1. Open **Oracle VM VirtualBox** and start the **Cloudera QuickStart VM**.
2. **Start the Service:** Open Terminal (Applications -> System Tools -> Terminal) and type: `sudo /home/cloudera/cloudera-manager --force --express`. Wait for it to say "Started".
3. **Verify in Browser:** Open Firefox inside the VM. 
   * *If bookmarked:* Click "Cloudera Manager". 
   * *If NOT bookmarked:* Click the address bar, type `http://quickstart.cloudera:7180` (or `http://localhost:7180`) and hit Enter.
4. Log in with Username: **cloudera** / Password: **cloudera**. Ensure HDFS and YARN show green checkmarks.

---

## 1. HDFS (Cloudera Terminal)
* **App to Open:** Cloudera VM Terminal.
* **How to Launch:** Applications -> System Tools -> Terminal.

```bash
# Basic Navigation & Creation
hdfs dfs -pwd                                      # Display present working directory
hdfs dfs -mkdir /user/cloudera/C25012              # Create directory using your Roll No
hdfs dfs -touchz /user/cloudera/C25012/test.txt    # Create zero-length (empty) file
hdfs dfs -ls /user/cloudera/C25012                 # Display list of files

# Moving Data
hdfs dfs -copyFromLocal local.txt /user/cloudera/C25012/  # Copy local to HDFS
hdfs dfs -put local.txt /user/cloudera/C25012/            # Same as above
hdfs dfs -cp /user/cloudera/C25012/test.txt /user/cloudera/backup/ # Copy within HDFS
hdfs dfs -mv /user/cloudera/C25012/test.txt /user/cloudera/backup/ # Move within HDFS

# Viewing & Deleting
hdfs dfs -cat /user/cloudera/C25012/test.txt       # Print file contents
hdfs dfs -rm -r /user/cloudera/C25012              # Delete directory recursively
```

---

## 2. MapReduce (Java)
* **App to Open:** Eclipse IDE (for coding) -> Terminal (for execution).
* **Failsafe Setup in Eclipse:**
  1. File -> New -> Java Project (Name it `WordCount`).
  2. Right-click Project -> Build Path -> Configure Build Path -> Libraries -> **Add External JARs**.
  3. Navigate to **`File System /usr/lib/hadoop/client`**. Select ALL files inside and click OK.
  4. Right-click `src` -> New -> Class. Write Mapper, Reducer, and Driver.
  5. Right-click Project -> Export -> Java -> JAR File -> Name it `C25012.jar` and save to Desktop.

### Execution in Terminal
```bash
hdfs dfs -put /home/cloudera/Desktop/C25012.jar /user/cloudera  # Upload JAR to HDFS
hadoop jar C25012.jar DriverClass input.txt out_dir             # Run Job
hdfs dfs -cat out_dir/part-r-00000                              # View Result
```

### Code: WordCount
```java
// Mapper
public class WCMapper extends Mapper<LongWritable, Text, Text, IntWritable> { 
    public void map(LongWritable key, Text value, Context context) throws IOException, InterruptedException { 
        for (String word : value.toString().split("\s+")) { 
            context.write(new Text(word), new IntWritable(1)); 
        } 
    } 
} 

// Reducer
public class WCReducer extends Reducer<Text, IntWritable, Text, IntWritable> { 
    public void reduce(Text key, Iterable<IntWritable> values, Context context) throws IOException, InterruptedException { 
        int sum = 0; 
        for (IntWritable val : values) sum += val.get(); 
        context.write(key, new IntWritable(sum)); 
    } 
} 
```

### Code: Union
```java
// Mapper (Emits line as key, empty value)
public class UnionMapper extends Mapper<Object, Text, Text, Text> { 
    public void map(Object key, Text value, Context context) throws IOException, InterruptedException { 
        context.write(value, new Text("")); 
    } 
} 

// Reducer (Emits only unique keys)
public class UnionReducer extends Reducer<Text, Text, Text, Text> { 
    public void reduce(Text key, Iterable<Text> values, Context context) throws IOException, InterruptedException { 
        context.write(key, null); 
    } 
} 
```

---

## 3. MongoDB (Mongo Shell)
* **App to Open:** Cloudera VM Terminal.
* **How to Launch:** Type `mongo` and hit Enter.

```javascript
use MBA; // Or 'college' depending on the question

// Create & Insert (Single & Multiple)
db.MBAStd.insertOne({ std_id: 1, fname: "Shreyash", lname: "Bhosale", std_subject: "BDAV", std_sem: 3 });
db.MBAStd.insertMany([
  { std_id: 2, fname: "Harsh", std_subject: "DSCC", std_sem: 3 },
  { std_id: 3, fname: "Sahil", std_subject: "STQA", std_sem: 3 }
]);

// Find & Sort
db.MBAStd.find({ std_id: 1 }); // Find by ID
db.MBAStd.find().sort({ std_id: 1 }); // Ascending sort (use -1 for desc)

// Update
db.MBAStd.updateOne({ std_id: 1 }, { $set: { std_subject: "Cyber", std_sem: 4 } });

// Indexing
db.MBAStd.createIndex({ std_id: 1 }); // Create index
db.MBAStd.dropIndex({ std_id: 1 }); // Drop index

// Delete
db.employee.deleteMany({ job: "SALESMAN" }); // Delete specific records
db.employee.deleteMany({}); // Delete all records
```

---

## 4. Hive (Hive CLI)
* **App to Open:** Cloudera VM Terminal.
* **How to Launch:** Type `hive` and hit Enter.

```sql
-- Table Creation & Data Loading
CREATE TABLE Customer(cust_id INT, cust_name STRING, age INT, salary INT) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
CREATE TABLE Order(Order_id INT, cust_id INT, amount INT, payment STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
LOAD DATA LOCAL INPATH 'cust.txt' INTO TABLE Customer;

-- Joins
SELECT * FROM Customer c LEFT OUTER JOIN Order o ON c.cust_id = o.cust_id;
SELECT * FROM Customer c RIGHT OUTER JOIN Order o ON c.cust_id = o.cust_id;
SELECT * FROM Customer c FULL OUTER JOIN Order o ON c.cust_id = o.cust_id;

-- Views & Aggregation
CREATE VIEW HighSalary AS SELECT * FROM Customer WHERE salary > 25000;
SELECT AVG(salary) FROM Customer;
SELECT MAX(salary) FROM Customer;
```

---

## 5. Pig (Pig Local Mode)
* **App to Open:** Cloudera VM Terminal.
* **How to Launch:** Type `pig -x local` and hit Enter. Wait for the `grunt>` prompt.

```pig
-- Load Data
emp = LOAD 'employee_data.txt' USING PigStorage(',') AS (empcode:int, empfname:chararray, emplname:chararray, designation:chararray, hiredate:chararray, salary:int, commission:int);

-- Operations
flt_emp = FILTER emp BY salary > 25000;              -- FILTER
uniq_emp = DISTINCT emp;                             -- DISTINCT
grp_emp = GROUP emp BY designation;                  -- GROUP BY
ord_emp = ORDER emp BY salary DESC;                  -- ORDER BY
lim_emp = LIMIT ord_emp 10;                          -- LIMIT

DUMP ord_emp; -- Execute and print to screen
```

---

## 6. Apache Spark (Scala REPL)
* **App to Open:** Cloudera VM Terminal.
* **How to Launch:** Type `spark-shell` and hit Enter. Wait for the `scala>` prompt.
* **Failsafe Step (If you get "Stopped SparkContext" error):**
  Type: `val conf = new SparkConf().setMaster("local[*]"); val sc = new SparkContext(conf)`

```scala
// Load File & Basic Functions
val rdd = sc.textFile("file:///home/cloudera/data.txt")
rdd.collect() // Returns all elements as an array
rdd.count()   // Returns number of elements
rdd.first()   // Returns first element
rdd.take(5)   // Returns first 5 elements

// Map & FlatMap
val mapped = rdd.map(line => line.toUpperCase())
val words = rdd.flatMap(line => line.split(" "))
words.distinct().collect() // Returns unique elements

// WordCount in one line
rdd.flatMap(_.split(" ")).map((_, 1)).reduceByKey(_ + _).collect().foreach(println)

// Union & Intersection on Numbers
val rdd1 = sc.parallelize(Seq(1, 2, 3, 4))
val rdd2 = sc.parallelize(Seq(3, 4, 5, 6))
rdd1.union(rdd2).collect()        // Result: 1, 2, 3, 4, 3, 4, 5, 6
rdd1.intersection(rdd2).collect() // Result: 3, 4
```

---

## 7. Tableau (Visual UI)
* **App to Open:** Tableau Desktop app (on your base Windows/Mac machine, outside the Cloudera VM).
* **How to Launch:** Open Tableau, click **Connect to Data**, and select the `.xlsx` or `.csv` dataset.

### Execution (Drag & Drop strictly in this order):
* **Category/Region/State Wise Sales:** Drag `Product Category` (or `Region`, or `State`) to **Rows**. Drag `Sales` to **Columns**. Click the Sort Descending icon.
* **Top 10 Products by Sales within Region:** Drag `Region` then `Product Name` to **Rows**. Drag `Sales` to **Columns**. Right-click `Product Name` in Rows -> Filter -> Top -> By Field (Top 10 by Sales Sum).
* **Highest Order Qty & Avg Discount Rate:** Drag `Customer Segment` to **Rows**. Drag `Order Quantity` and `Discount` to **Columns**. Right-click the `Discount` pill -> Measure -> Average.
* **Percent of Total Sales (Home Office - July 2014):** Drag `Customer Segment` to **Rows**. Drag `Sales` to **Text** (Marks card). Right-click `Sales` -> Quick Table Calculation -> Percent of Total. Drag `Order Date` to **Filters** -> select Month/Year (July 2014).
* **Maps:** Right-click `Country` in the Data pane -> Hierarchy -> Create Hierarchy (Name it Geography). Drag `State` and `City` into it. Double-click `State` to generate the map. Drag `Sales` to the **Color** and **Label** marks.
* **Calculated Tooltips (Profit Ratio):** Right-click blank space in Data pane -> Create Calculated Field. Type `SUM([Profit]) / SUM([Sales])`. Drag this new field to the **Tooltip** square on the Marks card.
