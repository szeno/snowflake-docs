Categories:
:   [Data generation functions](/sql-reference/functions-data-generation)

# UUIDV7

Generates a version 7 (time-ordered) RFC 9562-compliant universally unique identifier (UUID)
and returns it as a [UUID](/sql-reference/data-types-uuid) value.

## Syntax

Copy code

```
UUIDV7()
```

## Arguments

None.

## Returns

The return type is [UUID](/sql-reference/data-types-uuid).

## Usage notes

- UUIDV7 generates a version 7 UUID. A version 7 UUID encodes a 48-bit Unix epoch timestamp in
  milliseconds in the most significant bits, so values generated later tend to sort after values
  generated earlier.
- The function is non-deterministic. Each call returns a new UUID value.
- Don’t use UUIDV7 as a time-based sequence generator. If more than 64 UUIDs are generated within
  a single microsecond, the values remain unique, but the sequence is no longer strictly monotonic.
- Within a query, ordering by generation time isn’t guaranteed unless you apply an explicit
  `ORDER BY` on the generated UUID values. When you order by those values, the order corresponds
  to their generation time.
- To read the embedded timestamp from a version 7 UUID, use
  [EXTRACT](/sql-reference/functions/extract) with the `epoch_millisecond` part. You can then convert
  the milliseconds to a timestamp with [TO\_TIMESTAMP](/sql-reference/functions/to_timestamp) by specifying a
  scale of `3`.
- For random (version 4) or named (version 5) UUID strings, use [UUID\_STRING](/sql-reference/functions/uuid_string).

## Examples

Generate a version 7 UUID:

Copy code

```
SELECT UUIDV7();
```

```
+--------------------------------------+
| UUIDV7()                             |
|--------------------------------------|
| 01a21244-b578-7089-8014-1401dfd8fe2d |
+--------------------------------------+
```

Create a table that generates a version 7 UUID for each inserted row:

Copy code

```
CREATE OR REPLACE TABLE sample_uuidv7_table (
  id UUID DEFAULT UUIDV7() NOT NULL,
  sample_column VARCHAR);

INSERT INTO sample_uuidv7_table (sample_column) VALUES
  ('value_a'),
  ('value_b');

SELECT * FROM sample_uuidv7_table ORDER BY id;
```

```
+--------------------------------------+---------------+
| ID                                   | SAMPLE_COLUMN |
|--------------------------------------+---------------|
| 01a21246-54e2-70f8-80fd-a9fa6ed155af | value_a       |
| 01a21246-54e2-70f8-816b-d83dacd5ce40 | value_b       |
+--------------------------------------+---------------+
```

Cast a UUID value to a string:

Copy code

```
SELECT UUIDV7()::VARCHAR AS uuid_as_string;
```

```
+--------------------------------------+
| UUID_AS_STRING                       |
|--------------------------------------|
| 01a21246-58e0-731e-8027-8992d27623b4 |
+--------------------------------------+
```

Extract the embedded Unix epoch timestamp in milliseconds from a version 7 UUID, then convert
the milliseconds to TIMESTAMP\_NTZ and TIMESTAMP\_LTZ values. The scale argument `3` tells
[TO\_TIMESTAMP](/sql-reference/functions/to_timestamp) that the numeric input is in milliseconds:

Copy code

```
SELECT
  id,
  EXTRACT(EPOCH_MILLISECOND FROM id) AS epoch_ms,
  TO_TIMESTAMP_NTZ(EXTRACT(EPOCH_MILLISECOND FROM id), 3) AS created_ntz,
  TO_TIMESTAMP_LTZ(EXTRACT(EPOCH_MILLISECOND FROM id), 3) AS created_ltz
FROM sample_uuidv7_table
ORDER BY id;
```

```
+--------------------------------------+---------------+-------------------------+-------------------------------+
| ID                                   | EPOCH_MS      | CREATED_NTZ             | CREATED_LTZ                   |
|--------------------------------------+---------------+-------------------------+-------------------------------|
| 01a21246-54e2-70f8-80fd-a9fa6ed155af | 1795602928866 | 2026-11-25 10:35:28.866 | 2026-11-25 02:35:28.866 -0800 |
| 01a21246-54e2-70f8-816b-d83dacd5ce40 | 1795602928866 | 2026-11-25 10:35:28.866 | 2026-11-25 02:35:28.866 -0800 |
+--------------------------------------+---------------+-------------------------+-------------------------------+
```

Note

The TIMESTAMP\_LTZ value depends on the session [TIMEZONE](/sql-reference/parameters#label-timezone) parameter.
The example output assumes `America/Los_Angeles`. Rows inserted in the same statement can share
the same millisecond timestamp and still sort in generation order when you use `ORDER BY` on the
UUID values.

You can also convert a known version 7 UUID literal. The following example uses scale `3` so that
[TO\_TIMESTAMP](/sql-reference/functions/to_timestamp) treats the extracted value as milliseconds:

Copy code

```
SELECT
  EXTRACT(EPOCH_MILLISECOND FROM '0190f3c2-7b1e-7a3c-8f2d-1a2b3c4d5e6f'::UUID) AS epoch_ms,
  TO_TIMESTAMP_NTZ(
    EXTRACT(EPOCH_MILLISECOND FROM '0190f3c2-7b1e-7a3c-8f2d-1a2b3c4d5e6f'::UUID),
    3) AS created_ntz,
  TO_TIMESTAMP_LTZ(
    EXTRACT(EPOCH_MILLISECOND FROM '0190f3c2-7b1e-7a3c-8f2d-1a2b3c4d5e6f'::UUID),
    3) AS created_ltz;
```

```
+---------------+-------------------------+-------------------------------+
| EPOCH_MS      | CREATED_NTZ             | CREATED_LTZ                   |
|---------------+-------------------------+-------------------------------|
| 1722076527390 | 2024-07-27 10:35:27.390 | 2024-07-27 03:35:27.390 -0700 |
+---------------+-------------------------+-------------------------------+
```
