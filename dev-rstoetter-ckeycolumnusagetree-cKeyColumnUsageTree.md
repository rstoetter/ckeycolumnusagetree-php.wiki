rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree - of API Reference dev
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


*   protected [cKeyColumnUsageTree::$m_obj_ac_key_column_usage](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A%24m_obj_ac_key_column_usage)
*   static  public [cKeyColumnUsageTree::$m_version](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A%24m_version)

## methods of class cKeyColumnUsageTree
-------

* [cKeyColumnUsageTree::AddAllReferringTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AAddAllReferringTables())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::AddAllReferringTables()
```
* [cKeyColumnUsageTree::AddObjectAdresses()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AAddObjectAdresses())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::AddObjectAdresses()
```
* [cKeyColumnUsageTree::CollectAllDependencyPaths()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllDependencyPaths())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllDependencyPaths(array $a_dependeny_paths, string $target_table_name, boolean $add_table_recursions)
```
* [cKeyColumnUsageTree::CollectAllReferencedTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllReferencedTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllReferencedTables(array $ary, string $table_name, boolean $recursive)
```
* [cKeyColumnUsageTree::CollectAllReferencingTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllReferencingTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllReferencingTables(array $ary, string $table_name, boolean $recursive)
```
* [cKeyColumnUsageTree::CollectAllSelfReferencingTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ACollectAllSelfReferencingTables())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllSelfReferencingTables(array $a_table_names)
```
* [cKeyColumnUsageTree::DependsOn()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ADependsOn())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::DependsOn(string $referrer, string $referred_table_name, boolean $recursive)
```
* [cKeyColumnUsageTree::DependsOnExt()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ADependsOnExt())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::DependsOnExt(string $referrer, string $referred_table_name, boolean $recursive, integer $level, array $a_path)
```
* [cKeyColumnUsageTree::InsertRelation()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AInsertRelation())
```
      public  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::InsertRelation(\rstoetter\libsqlphp\cKEY_COLUMN_USAGE_Entry $obj)
```
* [cKeyColumnUsageTree::IsPathPart()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AIsPathPart())
```
      private  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::IsPathPart($a_path_part, $a_path_long)
```
* [cKeyColumnUsageTree::IsReferredDirectlyBy()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AIsReferredDirectlyBy())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::IsReferredDirectlyBy(string $referred_table_name, string $referrer)
```
* [cKeyColumnUsageTree::IsSelfReferencingTable()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3AIsSelfReferencingTable())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::IsSelfReferencingTable(string $table_name)
```
* [cKeyColumnUsageTree::PathIsPart()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3APathIsPart())
```
      private  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::PathIsPart($a_path_1, $a_path_2)
```
* [cKeyColumnUsageTree::PathPartRegistered()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3APathPartRegistered())
```
      private  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::PathPartRegistered(array $a_path_part, array $a_paths)
```
* [cKeyColumnUsageTree::PathRegistered()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3APathRegistered())
```
      private  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::PathRegistered(array $a_path_cmp, array $a_paths)
```
* [cKeyColumnUsageTree::RefersDirectlyTo()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3ARefersDirectlyTo())
```
      public  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::RefersDirectlyTo(string $referrer, string $referenced_table_name)
```
* [cKeyColumnUsageTree::_AddAllReferringTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_AddAllReferringTables())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_AddAllReferringTables(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $tree)
```
* [cKeyColumnUsageTree::_AddObjectAdresses()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_AddObjectAdresses())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_AddObjectAdresses(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $tree)
```
* [cKeyColumnUsageTree::_CollectAllDependencyPaths()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_CollectAllDependencyPaths())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllDependencyPaths(array $a_dependency_paths, string $target_table_name, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $tree, boolean $add_table_recursions, array $a_path, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $obj_recursive)
```
* [cKeyColumnUsageTree::_CollectAllReferencedTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_CollectAllReferencedTables())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllReferencedTables(array $a_collected, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_actual, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_referenced)
```
* [cKeyColumnUsageTree::_CollectAllReferencingTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_CollectAllReferencingTables())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllReferencingTables(array $a_collected, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_actual, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_referenced)
```
* [cKeyColumnUsageTree::_CollectAllSelfReferencingTables()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_CollectAllSelfReferencingTables())
```
      protected  mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllSelfReferencingTables(array $a_table_names, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $tree)
```
* [cKeyColumnUsageTree::_DependsOn()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_DependsOn())
```
      protected  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_DependsOn(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj, string $referencing_table_name, integer $level, array $a_act_path, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $obj_recursive)
```
* [cKeyColumnUsageTree::_IsSelfReferencingTable()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A_IsSelfReferencingTable())
```
      protected  boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_IsSelfReferencingTable(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj)
```
* [cKeyColumnUsageTree::__construct()](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree%3A%3A__construct())
```
      public  \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::__construct(\rstoetter\libsqlphp\cKEY_COLUMN_USAGE $obj_ac_key_column_usage)
```
