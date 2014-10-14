# How to use the library to run a 3e process

First, create a new Process object. The first parameter is the name of custom 3e Process, and the second is the name of the 3e Object being manipulated. For example:

`var p = new Process("WsMatter", "Matter");`

You then need to specify the operation to perform. To insert a new record, use:

`var op = p.AddOperation();`

To update or delete a record you need to specify which record. The first way is to pass in the primary key value which will be either a string, an integer, or a guid:

`var op = p.EditOperation(12345);`

Some archetypes in 3e like Matter, Client, Timekeeper, and BankAcct have an alias property which you can use as an alternative identifier. You should specify the name of the alias column, and the alias value itself will always be a string:

`var op = p.EditOperationByAlias("Number", "LS1000.00001");`

You can also select a record by its position:

`p.DeleteOperationByPosition(0);`

though this option is more useful when a child record needs to be updated.

A delete operation will delete the specified record, plus any and all related child records as defined by the definition of the 3e Object.

For add and edit operations you need to specify the new attribute values. Attributes are defined by the 3e object rather than the archetype and so may include items that have no physical presence in the database.

`op.AddAttribute("Description", "A new matter");`

You can, as before, specify values using an alias property:

`op.AddAttribute("Client", "Number", "LS1000");`

For an add operation, you must specify all the attributes that are marked required so that the record can be saved successfully.


