# Getting started




***
***
***
***
***
## Functions


### `listDbs()`
>
>Returns a list of databases in current directory




***
***
***
***
***
## `open()` class and its methods
> * ###### `open( fileName, *createFormatting, *fillerByte )`


### When creating the object
> Loading is done by passing the database name: 
>
> ![image](https://user-images.githubusercontent.com/39991711/199337350-2ff41ab7-562f-43b6-a333-7f200144a503.png)
>
> Or if you wants to create a database you give it create parameters:
>
> ![Screenshot_1](https://user-images.githubusercontent.com/39991711/199336863-1fee2141-f541-4ea9-b977-4d595fdabea7.png)
>
> Argument `createFormatting` must be a dictionary whose keys are used as column names, and the key values are the allocated space for each column value.
>
> Third argument is the filler byte, and is mandatory it's not used when inserting information into database. Seperator byte is by default `~` if not specified.


### `insert()`
> * ###### `insert( insertParameters )`

> ![image](https://user-images.githubusercontent.com/39991711/199343494-d7eccb0b-a8e4-4abb-ad8f-7491f9923c31.png)
>
> Similar to creating the database, the argument `insertParameters` must be a dictionary whose keys are used as column names, but here the key values are instead used as the information to insert.
>
> `insertParameters` must match the database formatting specified in the creation of the database (`createFormatting`).



