Method CollectAllDependencyPaths( )
-----
```
 public   mixed rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree::CollectAllDependencyPaths(array $a_dependeny_paths, string $target_table_name, boolean $add_table_recursions)
```
* Namespace : rstoetter\ckeycolumnusagetree
* Class name: [cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)
* This method is defined by [rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree](rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)

Collects all dependencies found in the whole tree from the tables found, which refer to $target_table_name.





#### Arguments
* $a_dependeny_paths **array**
* $target_table_name **string** - &lt;p&gt;the target table which could be referred by lots of dependency paths&lt;/p&gt;
* $add_table_recursions **boolean** - &lt;p&gt;if true, then self referencing tables will be considered, too. It defaults to true&lt;/p&gt;





