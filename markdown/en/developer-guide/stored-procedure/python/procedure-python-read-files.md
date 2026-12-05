# Reading files with a Python stored procedure

## Reading from stages

By using the `SnowflakeFile` class in the Snowpark `snowflake.snowpark.files` module, your Python handler can dynamically read a
file [from either internal or external stages](/sql-reference/sql/create-stage).

Snowflake supports reading files with `SnowflakeFile` for both stored procedures and user-defined functions. For more information
about reading files in your handler code, as well as more examples, refer to [Reading a File with a Python UDF Handler](/developer-guide/udf/python/udf-python-examples#label-udf-python-read-files).

## Example

This example demonstrates how to create and call an [owner’s rights stored procedure](/developer-guide/stored-procedure/stored-procedures-rights)
that reads a file using the `SnowflakeFile` class.

Create the stored procedure with an in-line handler, specifying the input mode as binary by passing `rb` for the `mode` argument:

Copy code

```
CREATE OR REPLACE PROCEDURE calc_phash(file_path string)
RETURNS STRING
LANGUAGE PYTHON
RUNTIME_VERSION = '3.9'
PACKAGES = ('snowflake-snowpark-python','imagehash','pillow')
HANDLER = 'run'
AS
$$
from PIL import Image
import imagehash
from snowflake.snowpark.files import SnowflakeFile

def run(ignored_session, file_path):
    with SnowflakeFile.open(file_path, 'rb') as f:
        return imagehash.average_hash(Image.open(f))
$$;
```

Call the stored procedure:

Copy code

```
CALL calc_phash(build_scoped_file_url(@my_files, 'my_image.jpg'));
```

## Passing a FILE value to a stored procedure

A stored procedure can take an argument of the [FILE data type](/sql-reference/data-types-unstructured#label-data-types-file).
As in a UDF, the handler receives the argument as a `FileMetadata` object that you can inspect and pass to
`SnowflakeFile.open`. For the list of `FileMetadata` properties and when to pass `require_scoped_url=False`, see
[Passing a FILE value to a UDF](/developer-guide/udf/python/udf-python-examples#label-udf-python-file-argument).

The following stored procedure checks that a file is an image, and then returns its dimensions:

Copy code

```
CREATE OR REPLACE PROCEDURE describe_image(image_file FILE)
  RETURNS STRING
  LANGUAGE PYTHON
  RUNTIME_VERSION = '3.14'
  PACKAGES = ('snowflake-snowpark-python', 'pillow')
  HANDLER = 'run'
AS
$$
from PIL import Image
from snowflake.snowpark.files import FileMetadata, SnowflakeFile

def run(session, image_file: FileMetadata) -> str:
    if not image_file.content_type or not image_file.content_type.startswith("image/"):
        return f"rejected: content_type={image_file.content_type}"
    with SnowflakeFile.open(image_file, "rb", require_scoped_url=False) as stream:
        with Image.open(stream) as image:
            width, height = image.size
    return f"{image_file.relative_path}: {width}x{height}, {image_file.size} bytes"
$$;
```

Call the stored procedure with a FILE value:

Copy code

```
CALL describe_image(TO_FILE('@my_files', 'my_image.jpg'));
```
