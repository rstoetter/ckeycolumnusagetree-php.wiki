
# Reference of the github repository ckeycolumnusagetree-php

## purpose

The class cKeyColumnUsageTree represents a sorted collection of the key column usage of a mysql database. The main purpose of the class is to determine the dependencies of the tables among each other: The class is able to find dependency paths of more than two tables, when another tables are involved. Dependencies which include self referencing tables are considered, too.

## namespace

- The namespace of the classes is **\rstoetter\ckeycolumnusagetree**.

## The API for those, who want to use the classes in their code

  - the classes are listed in the **[Api Index](pub-rstoetter-ckeycolumnusagetree--index.md)**

- The repository consists of

  - The main class

    **[cKeyColumnUsageTree](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)** which implements the key column usage tree

  - Helper classes 
  
    **[cKeyColumnUsageTreeNode](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNode)** which implements a node in the tree
    
    **[cKeyColumnUsageTreeNodeData](pub-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData)** which implements the data of a tree node

## The Dev API for developers, who want to add features to the classes or to subclass the classes

  - the classes are listed in the **[Developers Api Index](dev-rstoetter-ckeycolumnusagetree--index.md)**

- The repository consists of

  - The main class

    **[cKeyColumnUsageTree](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTree)** which implements the key column usage tree

  - Helper classes 
  
    **[cKeyColumnUsageTreeNode](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNode)** which implements a node in the tree
    
    **[cKeyColumnUsageTreeNodeData](dev-rstoetter-ckeycolumnusagetree-cKeyColumnUsageTreeNodeData)** which implements the data of a tree node

<!---
* The class **[<the class name>](<the name of the maintainer>-<the name of the namespace without the maintainer>-<the class name>)** <the description>
  
  ie:
* The class **[cBalancedBinaryTreeNode](rstoetter-cbalancedbinarytree-cBalancedBinaryTreeNode)** which represents a node in the tree
-->

## howto



## description  

The class cKeyColumnUsageTree is the main class of the repository \\rstoetter\\ckeycolumnusagetree-php.

The class cKeyColumnUsageTree represents a sorted collection of the key column usage of a mysql database. The main purpose of the class
cKeyColumnUsageTree is to determine the dependencies of the tables among each other: The class cKeyColumnUsageTree is able
to find dependency paths of more than two tables, when another tables are involved. Dependencies which include self referencing 
tables are considered, too.

Only mysql databases are supported at the moment

## helper classes

There are some helper classes, which are significantly involved in adding functionality to the class cKeyColumnUsageTree:

### The class cKeyColumnUsageTreeNode represents a single node in trees of the type \\rstoetter\\ckeycolumnusagetree\\cKeyColumnUsageTree. The class manages the data part, which can be retrieved by using the method GetData( )

### The class cKeyColumnUsageTreeNodeData implements the data part of the nodes in trees of the type \\rstoetter\\ckeycolumnusagetree\\cKeyColumnUsageTree

You will need PHP 7 or later to use this repository

## usage

An usage example would be:

```php

   $schema_name = 'give me the name of my database';
   $table_name = 'give me the name of an existing table in the schema';
  
   // open the database
   $mysqli = new mysqli(
                    'the database host',
                    'the database account name',
                    'the password of the database account',
                    $schema_name
                );
  
  
   // retrieve the key column usage information from the database
   $obj_ac_key_column_usage = new \rstoetter\libsqlphp\cKEY_COLUMN_USAGE( $schema_name, $mysqli );
  
   // build the sorted tree
   $obj_key_column_usage_tree = new \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree( $obj_ac_key_column_usage );
  
   // search for an item in the tree
   $obj_found = $obj_key_column_usage_tree->SearchByKey( $table_name ); 

   if ( $obj_found !== false ) {
        echo "\n the found node is associated with the table " . $obj_found->GetData( )->m_table_name;
   }


```

_____

## The API documentation

- If you want to use the repository ckeycolumnusagetree-php in your projects, then use the reference: [[ApiIndex]]

- If you want to use protected methods and member variables by subclassing the classes of the repository ckeycolumnusagetree-php in your projects, then use the reference: [[DevApiIndex]]

_____

