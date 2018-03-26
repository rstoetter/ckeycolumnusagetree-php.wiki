Method DependsOnExt( )
-----
```
 public   boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::DependsOnExt(string $referrer, string $referred_table_name, boolean $recursive, integer $level, array $a_path)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Returns true, if the table with the name $referrer refers to the table with the name $referred_table_name





#### Arguments
* $referrer **string** - &lt;p&gt;the name of the the table which could refer to $referred_table_name&lt;/p&gt;
* $referred_table_name **string** - &lt;p&gt;the name of the the table which could be referred by $referrer&lt;/p&gt;
* $recursive **boolean** - &lt;p&gt;is false by default. If $recursive is true, then not merely a direct relation between the two tables will be checked but all paths examined, whether there is a dependency over more than one table&lt;/p&gt;
* $level **integer** - &lt;p&gt;the recursion level we found the dependency path&lt;/p&gt;
* $a_path **array** - &lt;p&gt;the dependency path&lt;/p&gt;


#### Returns
    boolean true, if the table with the name $referrer refers to the table with the name $referred_table_name. In this case $level and $a_act_path will hold valid data




