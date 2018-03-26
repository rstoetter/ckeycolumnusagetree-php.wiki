Method IsReferredDirectlyBy( )
-----
```
 public   boolean rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::IsReferredDirectlyBy(string $referred_table_name, string $referrer)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Returns true, if the table with the name $referrer refers directly ( without other tables between ) to the table with the name
$referred_table_name





#### Arguments
* $referred_table_name **string** - &lt;p&gt;the target table which could be referred by $referrer&lt;/p&gt;
* $referrer **string** - &lt;p&gt;the source table which could refer to $referenced_table_name&lt;/p&gt;


#### Returns
    boolean true, if there is a direct referral from $referrer to $referred_table_name




