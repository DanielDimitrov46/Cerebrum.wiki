# Functions
## `create(fileName, arrangement, spaceFill)`

`fileName` is the file name (duh). Example would be `'database.txt'`.

`arrangement` is the wanted structure of the database. It parses a dictionary variable so that the keys are the column titles and the key values (int) are the max length a column value can be. Example would be `arrangement = {'name':15, 'family':20}`.

`spaceFill` is the special character, that will be used to fill the remaining space, set in the key value. Example would be `'~'`