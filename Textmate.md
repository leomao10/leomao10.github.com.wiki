## Folder References

In 'System Perference' -> 'Advanced' -> 'Folder References'

Put this in the 'File Pattern' to ignore log files in Rails App

    !(/\.(?!htaccess)[^/]*|\.(tmproj|o|pyc)|/Icon\r|/svn-commit(\.[2-9])?\.tmp|\.log)$