libregf comes with Python-bindings named pyregf.

Below are examples how use pyregf.
They assume you have a working version of pyregf on your system.
To build pyregf see [Building](Building).

# Import

To be able to use pyregf in your Python scripts add the following import:

```
import pyregf
```

# Get version

The get_version() module function can be used to retrieve the version of the pyregf.

```
pyregf.get_version()
```

This will return a textual string (Unicode) that contains the libregf version.
Since pyregf is a wrapper around libregf it does not have a separate version.

# Open file

```
regf_file = pyregf.file()

regf_file.open("NTUSER.DAT")

regf_file.close()
```

The explicit call to regf_file.close() is not required.

# Open file using a file-like object

```
file_object = open("NTUSER.DAT", "rb")

regf_file = pyregf.file()

regf_file.open_file_object(file_object)

regf_file.close()
```

The explicit call to regf_file.close() is not required.

# Also see

```
import pyregf

help(pyregf)
help(pyregf.file)
```

