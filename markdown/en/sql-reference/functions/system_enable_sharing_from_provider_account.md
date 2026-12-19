Categories:
:   [System functions](/sql-reference/functions-system) (Control)

# SYSTEM$ENABLE\_SHARING\_FROM\_PROVIDER\_ACCOUNT

Allows a provider organization outside your VPS deployment to share private listings into your VPS deployment.

You identify the provider organization by its name and the account locator of one of its accounts.

## Syntax

Copy code

```
SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT(
  '<provider_organization_name>',
  '<provider_account_locator>'
  [ , '<region>' ]
)
```

## Arguments

**Required:**

`'provider_organization_name'`
:   Name of the provider organization to allow, for example `ACME_ORG`. The provider can get this value by
    calling the [CURRENT\_ORGANIZATION\_NAME](/sql-reference/functions/current_organization_name) function.

`'provider_account_locator'`
:   Account locator of any account in the provider organization, for example `XY12345`. The provider can get this value
    by calling the [CURRENT\_ACCOUNT](/sql-reference/functions/current_account) function.

    You must specify the account locator. The account name (for example, `ACME_PROD`) and the
    `<organization_name>.<account_name>` form aren’t supported.

    Snowflake uses the account to confirm that you named the right provider organization. The function returns an
    error if the provider organization has no account with this locator.

**Optional:**

`'region'`
:   Snowflake region of the account, for example `AWS_US_EAST_1`. Don’t include a region group prefix: specify
    `AWS_US_EAST_1`, not `PUBLIC.AWS_US_EAST_1`.

    You only need this argument when the provider organization has accounts with the same account locator in more than
    one region. In that case, the function returns an error that asks you to specify the region. The provider can get
    this value by calling the [CURRENT\_REGION](/sql-reference/functions/current_region) function. Use only the part
    after the region group prefix. For example, if the function returns `PUBLIC.AWS_US_EAST_1`, specify `AWS_US_EAST_1`.

## Returns

Returns a VARCHAR value with one of the following messages:

| Message | Meaning |
| --- | --- |
| `Provider account added: <locator>.` | The provider organization can now share private listings into your VPS deployment. |
| `Provider account <locator> is already allowed.` | The provider organization was already allowed. Nothing changed. |
| `Account is allowed to share within organization.` | The provider organization is your own organization. Accounts in the same organization don’t need to be allowed. |

Expand

Show lessSee more

## Access control requirements

Only an organization administrator (a user with the ORGADMIN role) can call this function.

You must call the function from an account in your VPS deployment. If the current role isn’t ORGADMIN, or the current
account isn’t in a VPS deployment, the function returns an `Unknown function` error.

## Usage notes

- The function allows the provider organization to share into the VPS deployment where you call it. If your
  organization has accounts in more than one VPS deployment, call it from an account in each one.
- The function allows every account in the provider organization to share private listings into your VPS deployment,
  not only the account that you name. You only need to call it once for each provider organization. You don’t need to
  call it for each account in the organization.
- The provider organization must accept the Snowflake Provider and Consumer Terms before you call this function.
  Until it does, the provider organization isn’t visible from your VPS deployment, and the function returns an
  `Organization '<name>' does not exist` error.
- The function only allows the provider organization to share with your VPS deployment. It doesn’t share any data.
  After you allow the provider organization, the provider can add your VPS accounts as consumers of a private
  listing.
- You can call the function again with the same arguments. If the provider organization is already allowed, the
  function returns `Provider account <locator> is already allowed.` and makes no change.
- To remove a provider organization from the list of allowed organizations, contact
  [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

## Troubleshooting

| Error | Cause | Solution |
| --- | --- | --- |
| `Unknown function SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT` | The current role isn’t ORGADMIN, or the current account isn’t in a VPS deployment. | Run `USE ROLE ORGADMIN`, and make sure that you’re connected to an account in your VPS deployment. |
| `Organization '<name>' does not exist.` | The organization name is misspelled, or the provider organization hasn’t accepted the Snowflake Provider and Consumer Terms. | Ask the provider for the output of `SELECT CURRENT_ORGANIZATION_NAME();`, and use the value exactly as returned. If the name is correct, ask the provider to accept the Snowflake Provider and Consumer Terms. If they have, contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support) to confirm that your VPS deployment is enabled for listings from providers outside the VPS. |
| `Account '<locator>' does not exist or not authorized.` | The provider organization has no account with that account locator in the region that you specified. The account name might have been used instead of the account locator. | Ask the provider for the output of `SELECT CURRENT_ACCOUNT();`. If you specified a region, check it against the provider’s Snowflake region, as described for the `region` argument. |
| `Account '<locator>' exists in more than one region of organization '<name>'. Specify the account's region as the third argument.` | The provider organization has accounts with the same account locator in more than one region. | Ask the provider for their Snowflake region, as described for the `region` argument, and specify it as the third argument. |
| `invalid parameter 'region'` | The third argument isn’t a Snowflake region. A value with a region group prefix, such as `PUBLIC.AWS_US_EAST_1`, isn’t supported. | Specify only the Snowflake region, for example `'AWS_US_EAST_1'`. |
| `Organization '<name>' has not accepted 'Provider' monetization terms.` | The provider organization hasn’t accepted the Snowflake Provider and Consumer Terms. | Ask the provider’s organization administrator to accept the terms, and then call the function again. |
| `Remote management failed: Failed to allow provider account. Please contact Snowflake.` | Snowflake couldn’t complete the change in the provider’s region. This can happen if you call the function again shortly after a previous call succeeded. | Wait a few minutes and call the function again with the same arguments. If it returns `Provider account <locator> is already allowed.`, no further action is needed. Otherwise, contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support) and include the query ID. |

Expand

Show lessSee more

## Examples

Allow the provider organization `ACME_ORG`, identified by its account `XY12345`, to share private listings into
your VPS deployment:

Copy code

```
USE ROLE ORGADMIN;

SELECT SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT('ACME_ORG', 'XY12345');
```

```
+--------------------------------------------------------------------+
| SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT('ACME_ORG', 'XY12345') |
|--------------------------------------------------------------------|
| Provider account added: XY12345.                                   |
+--------------------------------------------------------------------+
```

If `ACME_ORG` has accounts with the locator `XY12345` in more than one region, specify the region of the account:

Copy code

```
SELECT SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT('ACME_ORG', 'XY12345', 'AWS_US_EAST_1');
```
