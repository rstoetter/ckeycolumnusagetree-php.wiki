rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode - of API Reference pub
-------


* Class name: cKeyColumnUsageTreeNode
* Namespace: rstoetter\ckeycolumnusagetree

* Parent class: rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode

## description

The class cKeyColumnUsageTreeNode implements a node in trees of the type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree
The class manages the data part, which can be retrieved by using the method GetData( )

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




## properties of class cKeyColumnUsageTreeNode
----------


*   static  public [cKeyColumnUsageTreeNode::$m_version](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNode%3A%3A%24m_version)

## methods of class cKeyColumnUsageTreeNode
-------

* [cKeyColumnUsageTreeNode::GetDump()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNode%3A%3AGetDump())
```
      public  string rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode::GetDump()
```
* [cKeyColumnUsageTreeNode::__construct()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNode%3A%3A__construct())
```
      public  \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode::__construct(string $table_name, string $referred_table_name)
```
* [cKeyColumnUsageTreeNode::__toString()](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNode%3A%3A__toString())
```
      public  string rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNode::__toString()
```
