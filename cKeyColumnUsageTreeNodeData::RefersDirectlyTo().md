Method RefersDirectlyTo( )
-----
```
 public   boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData::RefersDirectlyTo(string $referring_table_name)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTreeNodeData](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTreeNodeData](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData)

This method returns true, if the table $referring_table_name refers directly $this-&gt;m_table_name. There are no other tables referencing $this-&gt;m_table_name between $referring_table_name and $this-&gt;m_table_name





#### Arguments
* $referring_table_name **string** - &lt;p&gt;the table to examine&lt;/p&gt;


#### Returns
    boolean true, if $referring_table_name references $this-&gt;m_table_name directly




