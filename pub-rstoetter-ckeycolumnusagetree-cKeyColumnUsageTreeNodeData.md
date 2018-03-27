rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData - of API Reference pub
-------


* Class name: cKeyColumnUsageTreeNodeData
* Namespace: rstoetter\ckeycolumnusagetree


## description

The class cKeyColumnUsageTreeNodeData implements the data part of the nodes in trees of the type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree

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

// build the sorted key column usage tree of the database
$obj_key_column_usage_tree = new \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree( $obj_ac_key_column_usage );

// search for the node associated with the table $table_name
$obj_found = $obj_key_column_usage_tree->SearchByKey( $table_name );

// $obj_found is an object of type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode or false

if ( $obj_found !== false ) {

    $obj_data = $obj_found->GetData( );    // get the data part of type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData

     echo "\n the node is associated with the table '{$obj_data->m_table_name}' and the unique key of it is '" . $obj_found->GetKey( ) . "'";

 }


 ```




## properties of class cKeyColumnUsageTreeNodeData
----------


*   public [cKeyColumnUsageTreeNodeData::$m_a_referenced_table_objects](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A%24m_a_referenced_table_objects)
*   public [cKeyColumnUsageTreeNodeData::$m_a_referenced_tables](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A%24m_a_referenced_tables)
*   public [cKeyColumnUsageTreeNodeData::$m_a_referring_table_objects](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A%24m_a_referring_table_objects)
*   public [cKeyColumnUsageTreeNodeData::$m_a_referring_tables](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A%24m_a_referring_tables)
*   public [cKeyColumnUsageTreeNodeData::$m_table_name](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A%24m_table_name)
*   static  public [cKeyColumnUsageTreeNodeData::$m_version](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A%24m_version)

## methods of class cKeyColumnUsageTreeNodeData
-------

* [cKeyColumnUsageTreeNodeData::AddReferredTableName()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3AAddReferredTableName())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::AddReferredTableName(\rstoetter\ckeycolumnusagetree\string $referencing_table_name)
```
* [cKeyColumnUsageTreeNodeData::AddReferringTableObject()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3AAddReferringTableObject())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::AddReferringTableObject(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_node)
```
* [cKeyColumnUsageTreeNodeData::CollectAllDirectlyReferencedTables()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3ACollectAllDirectlyReferencedTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::CollectAllDirectlyReferencedTables(array $ary)
```
* [cKeyColumnUsageTreeNodeData::CollectAllDirectlyReferencingTables()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3ACollectAllDirectlyReferencingTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::CollectAllDirectlyReferencingTables(array $ary)
```
* [cKeyColumnUsageTreeNodeData::GetDump()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3AGetDump())
```
      public  string rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::GetDump()
```
* [cKeyColumnUsageTreeNodeData::GetKey()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3AGetKey())
```
      public  string rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::GetKey()
```
* [cKeyColumnUsageTreeNodeData::IsReferredDirectlyBy()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3AIsReferredDirectlyBy())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::IsReferredDirectlyBy(string $referencing_table_name)
```
* [cKeyColumnUsageTreeNodeData::RefersDirectlyTo()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3ARefersDirectlyTo())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::RefersDirectlyTo(string $referring_table_name)
```
* [cKeyColumnUsageTreeNodeData::RefersToAnyTable()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3ARefersToAnyTable())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::RefersToAnyTable(boolean $ignore_self_references)
```
* [cKeyColumnUsageTreeNodeData::__construct()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A__construct())
```
      public  \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::__construct(string $table_name)
```
* [cKeyColumnUsageTreeNodeData::__toString()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData%3A%3A__toString())
```
      public  string rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::__toString()
```
