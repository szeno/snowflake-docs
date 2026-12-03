Categories:
:   [System functions](/sql-reference/functions-system) (System Information)

# SYSTEM$GET\_ZEROCOPY\_CONNECTOR\_CONFIG

Returns the connection details of a Zero-Copy connector that you provide to the partner when you set up the connection. The output is in JSON format.

## Syntax

Copy code

```
SYSTEM$GET_ZEROCOPY_CONNECTOR_CONFIG('<connector_name>')
```

## Arguments

`connector_name`
:   The name of the Zero-Copy connector. Specify it as a string literal enclosed in single quotes.

    You can use a fully qualified name (`<db>.<schema>.<connector>`) or a partially qualified name.

## Returns

Returns a string that contains a JSON object. The fields depend on the partner of the connector.

| Field | Partner | Description |
| --- | --- | --- |
| `partner_software_instance_identifier` | SAP® BDC | The identifier that you enter as the External System Instance Identifier when you provision SAP® BDC Connect for Snowflake in SAP for Me. |
| `enrollment_code` | Salesforce | The Enrollment ID that you give to your Salesforce administrator so that they can create the Data Share Target in Salesforce Data Cloud. |
| `snowflake_oauth_issuer` | Salesforce | The token issuer that Salesforce trusts when Snowflake authenticates to Salesforce Data Cloud. |
| `snowflake_oauth_subject` | Salesforce | The token subject that Salesforce trusts when Snowflake authenticates to Salesforce Data Cloud. |

Expand

Show lessSee more

## Usage notes

- For a Salesforce connector, you can call the function before the connector is connected. You need the enrollment code to connect it.
- The function isn’t supported for Workday connectors, which have no connection details.

## Access control requirements

A role used to execute this operation must have the OPERATE privilege on the Zero-Copy connector.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Examples

Get the instance identifier of a SAP® BDC connector:

Copy code

```
SELECT SYSTEM$GET_ZEROCOPY_CONNECTOR_CONFIG('my_db.my_schema.my_sap_connector');
```

Copy code

```
{
  "partner_software_instance_identifier": "https://myorg-myaccount.snowflakecomputing.com"
}
```

Get the enrollment code of a Salesforce connector:

Copy code

```
SELECT SYSTEM$GET_ZEROCOPY_CONNECTOR_CONFIG('my_db.my_schema.my_sfdc_connector');
```

Copy code

```
{
  "enrollment_code": "a1b2c3d4-5678-4e9f-8a0b-1c2d3e4f5a6b",
  "snowflake_oauth_issuer": "https://oidc.example.snowflakecomputing.com",
  "snowflake_oauth_subject": "my_sfdc_connector_subject"
}
```
