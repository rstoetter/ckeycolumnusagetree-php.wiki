rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree - of API Reference pub
-------


* Class name: cKeyColumnUsageTree
* Namespace: rstoetter\ckeycolumnusagetree

* Parent class: rstoetter\cbalancedbinarytree\cBalancedBinaryTree

## description

The class cKeyColumnUsageTree is the main class of the repository rstoetter/ckeycolumnusagetree-php.

The class represents a sorted collection of the key column usage of a mysql database. The main purpose of the class
cKeyColumnUsageTree is to determine the dependencies of the tables among each other: The class cKeyColumnUsageTree is able
to find dependency paths of more than two tables, when another tables are involved. Dependencies which include self referencing
tables are considered, too.

The class \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree implements a sorted tree of the key column usage in the databse. The
nodes are objects of the type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode. The nodes contain a data object of type
\rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData. The data part can be retrieved from the node with its GetData() method

Only mysql databases are supported at the moment

## Usage:

 ```php

$schema_name = 'give me the name of my database';
$table_name = 'give me the name of an existing table in the schema';

// open the database
$mysqli = new mysqli(
                 'the database host',
                 'the database account name',
                 'the password of the database account',
                 $schema_name
             );


// retrieve the key column usage of the database
$obj_ac_key_column_usage = new \rstoetter\libsqlphp\cKEY_COLUMN_USAGE( $schema_name, $mysqli );

// build the sorted tree
$obj_key_column_usage_tree = new \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree( $obj_ac_key_column_usage );

// retrieve an item from the tree
$obj_found = $obj_key_column_usage_tree->SearchByKey( $table_name );

// print the table name of the found item
if  ( $obj_found !== false ) {
   echo "\n The node is associated with the table " . $obj_found->GetData( )->m_table_name;
}


 ```




## properties of class cKeyColumnUsageTree
----------


*   static  public [cKeyColumnUsageTree::$m_version](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A%24m_version)

## methods of class cKeyColumnUsageTree
-------

* [cKeyColumnUsageTree::CollectAllDependencyPaths()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllDependencyPaths())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllDependencyPaths(array $a_dependeny_paths, string $target_table_name, boolean $add_table_recursions)
```
* [cKeyColumnUsageTree::CollectAllReferencedTables()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllReferencedTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllReferencedTables(array $ary, string $table_name, boolean $recursive)
```
* [cKeyColumnUsageTree::CollectAllReferencingTables()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllReferencingTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllReferencingTables(array $ary, string $table_name, boolean $recursive)
```
* [cKeyColumnUsageTree::CollectAllSelfReferencingTables()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllSelfReferencingTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllSelfReferencingTables(array $a_table_names)
```
* [cKeyColumnUsageTree::DependsOn()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ADependsOn())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::DependsOn(string $referrer, string $referred_table_name, boolean $recursive)
```
* [cKeyColumnUsageTree::DependsOnExt()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ADependsOnExt())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::DependsOnExt(string $referrer, string $referred_table_name, boolean $recursive, integer $level, array $a_path)
```
* [cKeyColumnUsageTree::InsertRelation()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AInsertRelation())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::InsertRelation(\rstoetter\libsqlphp\cKEY_COLUMN_USAGE_Entry $obj)
```
* [cKeyColumnUsageTree::IsReferredDirectlyBy()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AIsReferredDirectlyBy())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::IsReferredDirectlyBy(string $referred_table_name, string $referrer)
```
* [cKeyColumnUsageTree::IsSelfReferencingTable()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AIsSelfReferencingTable())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::IsSelfReferencingTable(string $table_name)
```
* [cKeyColumnUsageTree::RefersDirectlyTo()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ARefersDirectlyTo())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::RefersDirectlyTo(string $referrer, string $referenced_table_name)
```
* [cKeyColumnUsageTree::__construct()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A__construct())
```
      public  \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::__construct(\rstoetter\libsqlphp\cKEY_COLUMN_USAGE $obj_ac_key_column_usage)
```
