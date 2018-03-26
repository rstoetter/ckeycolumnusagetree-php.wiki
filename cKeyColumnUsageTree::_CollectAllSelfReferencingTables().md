Method _CollectAllSelfReferencingTables( )
-----
```
 protected   mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllSelfReferencingTables(array $a_table_names, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $tree)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Collects the names of all self-referencing tables found in the tree starting with $tree into the array $a_table_names





#### Arguments
* $a_table_names **array** - &lt;p&gt;an array with the names of all self-referencing tables found in the subtree  $tree&lt;/p&gt;
* $tree **rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null** - &lt;p&gt;the subtree to traverse for self-referencing tables&lt;/p&gt;





