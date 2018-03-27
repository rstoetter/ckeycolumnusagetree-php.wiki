Method _CollectAllReferencingTables( )  - of API Reference dev
-----
```
 protected   mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_CollectAllReferencingTables(array $a_collected, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_actual, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj_referenced)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by the class rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree

Fills the array $a_collected with the table names directly or indirectly referring to the table object represented by $obj_referenced





#### Arguments
* $a_collected **array** - &lt;p&gt;the array which should be filled with the names of the tables referencing $obj_referenced as strings&lt;/p&gt;
* $obj_actual **\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode** - &lt;p&gt;|null $obj_actual the object we are examining now&lt;/p&gt;
* $obj_referenced **\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode** - &lt;p&gt;the table object the tables in $a_collected are referring to&lt;/p&gt;





