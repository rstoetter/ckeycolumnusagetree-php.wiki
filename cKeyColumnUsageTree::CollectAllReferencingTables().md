Method CollectAllReferencingTables( )
-----
```
 public   mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllReferencingTables(array $ary, string $table_name, boolean $recursive)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Fills the array $ary with the table names referring to $this-&gt;m_table_name directly





#### Arguments
* $ary **array** - &lt;p&gt;the array which should be filled with the names of the tables referencing directly or indirectly the table $table_name&lt;/p&gt;
* $table_name **string** - &lt;p&gt;the name of the table to examine&lt;/p&gt;
* $recursive **boolean** - &lt;p&gt;defaults to true. If false, then merely tables directly referenced by $this-&gt;m_table_name are collected&lt;/p&gt;





