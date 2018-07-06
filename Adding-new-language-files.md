t is possible to configure it but you'll need to include the language file in the NOSH code.  It is not currently in the code, though.

Here's the folder in the code where you enter the requisite files:
https://github.com/shihjay2/nosh2/tree/master/resources/lang/

and the english folder is here to see what it would look like:
https://github.com/shihjay2/nosh2/tree/master/resources/lang/en

You'll need to create a language folder (ie sp for Spanish) in the first link and include everything in the english folder and translate the values in the nosh.php file:
https://github.com/shihjay2/nosh2/blob/master/resources/lang/en/nosh.php

Here is more information about how the layout works as this system uses Laravel as the framework
https://laravel.com/docs/5.6/localization

Unfortunately, I'm the only developer so I would appreciate the help!