Method RefersToAnyTable( )
-----
```
 public   boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::RefersToAnyTable(boolean $ignore_self_references)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTreeNodeData](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData)

This method returns true, if the table $this-&gt;m_table_name refers directly to any table.





#### Arguments
* $ignore_self_references **boolean** - &lt;p&gt;if this parameter is true, then references to $this-&gt;m_table_name are ignored. This parameter defaults to false&lt;/p&gt;


#### Returns
    boolean true, if $this-&gt;m_table_name references to any other table directly




