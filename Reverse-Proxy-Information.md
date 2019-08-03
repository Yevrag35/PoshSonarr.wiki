Sonarr has the ability to specify a 'base Uri' for supporting reverse proxy situations (under Settings => General => URL Base).  

During testing, it's been found when POST/PUT API requests sent to Sonarr have to be redirected to accommodate the reverse proxy, they do **NOT** perform the changes that the request specified to do.  To that end, PoshSonarr now throws an error during the execution of Connect-SonarrInstance if it detects that a redirect has occurred.

A new parameter called "-AllowRedirects" has been added to get around this error, however, it's not recommended to use when editing/adding information with the cmdlets.