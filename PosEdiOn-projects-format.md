The PosEdiOn projects are sqlite files. This is a great advantage as these files can be accessed and manipulated with PosEdiOn-analyzer and also with standard tools. Sqlite API's for major programming languages (as Pyhon, for example) are available.

The structure of the sqlite database is as follows:

* TABLE segments:
   - segment_id (INTEGER PRIMARY KEY)
   - slsegment (TEXT): the text of the source language text
   - rawMT (TEXT): the text of the machine translated text
   - postED (TEXT): the text of the post-edited segment
   - status (TEXT): the status of the segment (todo, done, revise)
* TABLE actions
   - id (INTEGER PRIMARY KEY AUTOINCREMENT)
   - tipus (TEXT): the type of the action (K, key; M, mouse; C, control;...)
   - segment_id (INTEGER): the id of the segment where the action is performed
   - datetime (timestamp): the date and time when the action is performed
   - key_pressed (TEXT): which key is pressed
   - position (TEXT): the position of the cursos in the text area when the action is performed
   - len_posted (INT): the lenght of the post-edited segment after the action is performed
   - edit_mode (TEXT): the edit mode of the text area (Insert/Overwrite)
