# Python development

## Get version
```
import pyregf

pyregf.get_version()
```

## Open file
```
import pyregf


regf_file = pyregf.file()

regf_file.open("NTUSER.DAT")

regf_file.close()
```

The explicit call to regf_file.close() is not required.

## Open file using a file-like object
```
import pyregf


file_object = open("NTUSER.DAT", "rb")

regf_file = pyregf.file()

regf_file.open_file_object(file_object)

regf_file.close()
```

The explicit call to regf_file.close() is not required.

## Also see
```
import pyregf

help(pyregf)
help(pyregf.file)
```

