Method CollectAllReferencedTables( )
-----
```
 public   mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllReferencedTables(array $ary, string $table_name, boolean $recursive)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Fills the array $ary with the names of the tables the table $table_name is directly or indirectly  referring to





#### Arguments
* $ary **array** - &lt;p&gt;the array which should be filled with the the names of the referenced tables as strings&lt;/p&gt;
* $table_name **string** - &lt;p&gt;the name of the table to examine&lt;/p&gt;
* $recursive **boolean** - &lt;p&gt;defaults to true. If false, then merely tables directly referenced by $this-&gt;m_table_name are collected&lt;/p&gt;





