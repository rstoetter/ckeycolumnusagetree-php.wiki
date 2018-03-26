rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData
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



-   [[cKeyColumnUsageTreeNodeData::$m_a_referenced_table_objects]]


-   [[cKeyColumnUsageTreeNodeData::$m_a_referenced_tables]]


-   [[cKeyColumnUsageTreeNodeData::$m_a_referring_table_objects]]


-   [[cKeyColumnUsageTreeNodeData::$m_a_referring_tables]]


-   [[cKeyColumnUsageTreeNodeData::$m_table_name]]


-   static  [[cKeyColumnUsageTreeNodeData::$m_version]]



## methods of class cKeyColumnUsageTreeNodeData
-------


* [[cKeyColumnUsageTreeNodeData::AddReferredTableName()]]



* [[cKeyColumnUsageTreeNodeData::AddReferringTableObject()]]



* [[cKeyColumnUsageTreeNodeData::CollectAllDirectlyReferencedTables()]]



* [[cKeyColumnUsageTreeNodeData::CollectAllDirectlyReferencingTables()]]



* [[cKeyColumnUsageTreeNodeData::GetDump()]]



* [[cKeyColumnUsageTreeNodeData::GetKey()]]



* [[cKeyColumnUsageTreeNodeData::IsReferredDirectlyBy()]]



* [[cKeyColumnUsageTreeNodeData::RefersDirectlyTo()]]



* [[cKeyColumnUsageTreeNodeData::RefersToAnyTable()]]



* [[cKeyColumnUsageTreeNodeData::__construct()]]



* [[cKeyColumnUsageTreeNodeData::__toString()]]


