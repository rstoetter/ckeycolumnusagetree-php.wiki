Method _CollectAllDependencyPaths( )
-----
```
 protected   mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllDependencyPaths(array $a_dependency_paths, string $target_table_name, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $tree, boolean $add_table_recursions, array $a_path, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $obj_recursive)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Collects all dependencies found in the tree starting with $tree from the tables found, which refer to $target_table_name.

The search paths can be found in the array $a_dependency_paths



#### Arguments
* $a_dependency_paths **array** - &lt;p&gt;an array with all table dependecies found in the searched subtree. The array consists of arrays with table names ( the first table name is the source table name and the last table name is the target table name between source and target table there are aybe other tables)&lt;/p&gt;
* $target_table_name **string** - &lt;p&gt;the target table which could be referred by lots of dependency paths&lt;/p&gt;
* $tree **rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null** - &lt;p&gt;the subtree to traverse for dependencies&lt;/p&gt;
* $add_table_recursions **boolean** - &lt;p&gt;if true, then self referencing tables will be considered, too&lt;/p&gt;
* $a_path **array** - &lt;p&gt;the actual dependency path&lt;/p&gt;
* $obj_recursive **rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null** - &lt;p&gt;defaults to null. Is used, when we meet self-referencig tables&lt;/p&gt;





