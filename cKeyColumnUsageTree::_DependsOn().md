Method _DependsOn( )
-----
```
 protected   boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::_DependsOn(\rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode $obj, string $referencing_table_name, integer $level, array $a_act_path, \rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null $obj_recursive)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Returns true, if the table with the name $obj-&gt;m_table_name is depending on the table with the name $referencing_table_name





#### Arguments
* $obj **rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode** - &lt;p&gt;the table which could depend on $referencing_table_name&lt;/p&gt;
* $referencing_table_name **string** - &lt;p&gt;the target table which could be referred by $obj-&gt;m_table_name&lt;/p&gt;
* $level **integer** - &lt;p&gt;the actual recursion level&lt;/p&gt;
* $a_act_path **array** - &lt;p&gt;the actual dependency path&lt;/p&gt;
* $obj_recursive **rstoetter\cbalancedbinarytree\cBalancedBinaryTreeNode|null** - &lt;p&gt;defaults to null. Is used, when we meet self-referencig tables&lt;/p&gt;


#### Returns
    boolean true, if the table with the name $obj-&gt;m_table_name is depending on the table with the name $referencing_table_name. In this case contains $a_act_path the whole dependency path




