Method RefersDirectlyTo( )
-----
```
 public   boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::RefersDirectlyTo(string $referrer, string $referenced_table_name)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Returns true, if the table with the name $referrer refers directly ( without other tables between ) to the table with the name
$referenced_table_name





#### Arguments
* $referrer **string** - &lt;p&gt;the source table which could refer to $referenced_table_name&lt;/p&gt;
* $referenced_table_name **string** - &lt;p&gt;the target table which could be referred by $referrer&lt;/p&gt;


#### Returns
    boolean true, if there is a direct referral from $referrer to $referenced_table_name




