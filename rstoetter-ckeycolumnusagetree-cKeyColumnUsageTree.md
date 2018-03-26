rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree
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



-   [[cKeyColumnUsageTree::$m_obj_ac_key_column_usage]]


-   static  [[cKeyColumnUsageTree::$m_version]]



## methods of class cKeyColumnUsageTree
-------


* [[cKeyColumnUsageTree::AddAllReferringTables()]]



* [[cKeyColumnUsageTree::AddObjectAdresses()]]



* [[cKeyColumnUsageTree::CollectAllDependencyPaths()]]



* [[cKeyColumnUsageTree::CollectAllReferencedTables()]]



* [[cKeyColumnUsageTree::CollectAllReferencingTables()]]



* [[cKeyColumnUsageTree::CollectAllSelfReferencingTables()]]



* [[cKeyColumnUsageTree::DependsOn()]]



* [[cKeyColumnUsageTree::DependsOnExt()]]



* [[cKeyColumnUsageTree::InsertRelation()]]



* [[cKeyColumnUsageTree::IsPathPart()]]



* [[cKeyColumnUsageTree::IsReferredDirectlyBy()]]



* [[cKeyColumnUsageTree::IsSelfReferencingTable()]]



* [[cKeyColumnUsageTree::PathIsPart()]]



* [[cKeyColumnUsageTree::PathPartRegistered()]]



* [[cKeyColumnUsageTree::PathRegistered()]]



* [[cKeyColumnUsageTree::RefersDirectlyTo()]]



* [[cKeyColumnUsageTree::_AddAllReferringTables()]]



* [[cKeyColumnUsageTree::_AddObjectAdresses()]]



* [[cKeyColumnUsageTree::_CollectAllDependencyPaths()]]



* [[cKeyColumnUsageTree::_CollectAllReferencedTables()]]



* [[cKeyColumnUsageTree::_CollectAllReferencingTables()]]



* [[cKeyColumnUsageTree::_CollectAllSelfReferencingTables()]]



* [[cKeyColumnUsageTree::_DependsOn()]]



* [[cKeyColumnUsageTree::_IsSelfReferencingTable()]]



* [[cKeyColumnUsageTree::__construct()]]


