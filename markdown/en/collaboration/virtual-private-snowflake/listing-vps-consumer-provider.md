# Enabling the use of VPS Private Listings by using SQL

This topic explains how to enable Private Listings from a provider outside your
Virtual Private Snowflake (VPS) deployment, by using SQL.

An organization administrator in the VPS allows the provider’s organization by calling the
[SYSTEM$ENABLE\_SHARING\_FROM\_PROVIDER\_ACCOUNT](/sql-reference/functions/system_enable_sharing_from_provider_account)
system function. The provider is identified by its organization name and the account locator of
any one of its accounts.

This process involves two parties. The provider sends its organization information, the VPS
consumer’s organization administrator allows the provider organization, and then the provider
creates and shares the private listing. Each section below says who performs it.

## Provider: send your organization information to the VPS consumer

When you want to enable sharing with a consumer in a VPS, give the consumer your organization
information.

1. Run the following statement in any one of your accounts and send the results to the consumer:

   Copy code

   ```
   SELECT CURRENT_ORGANIZATION_NAME() AS organization_name,
          CURRENT_ACCOUNT() AS account_locator;
   ```

   If the consumer asks for your account’s region, send the Snowflake region without the region
   group prefix. For example, if `SELECT CURRENT_REGION();` returns `PUBLIC.AWS_US_EAST_1`, send
   `AWS_US_EAST_1`.

## VPS consumer: enable the consumption of VPS Private Listings by using SQL

Before you begin:

- Your organization must have accepted the cross-region disclaimer, as described in
  [Enable VPS collaboration with other organizations](/collaboration/virtual-private-snowflake/vps-enable-collaboration#label-vps-collab-enable-listings), and the provider organization must have accepted the
  Provider and Consumer Terms.
- Work with your data provider to get their organization name and the
  [account locator](/user-guide/admin-account-identifier#label-account-locator-identifier-find) of any one of its accounts.

Switch to the ORGADMIN role to perform these steps. If you don’t have access to the
ORGADMIN role, contact your organization administrator.

For information about this function, see
[SYSTEM$ENABLE\_SHARING\_FROM\_PROVIDER\_ACCOUNT](/sql-reference/functions/system_enable_sharing_from_provider_account).

1. Call the SYSTEM$ENABLE\_SHARING\_FROM\_PROVIDER\_ACCOUNT function, passing in the provider
   organization name and account locator:

   Copy code

   ```
   USE ROLE ORGADMIN;

   SELECT SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT('<provider_organization_name>', '<provider_account_locator>');
   ```
2. If the function returns an error that asks you to specify the account’s region, pass the
   Snowflake region as the third argument. Don’t include a region group prefix:

   Copy code

   ```
   SELECT SYSTEM$ENABLE_SHARING_FROM_PROVIDER_ACCOUNT('<provider_organization_name>', '<provider_account_locator>', 'AWS_US_EAST_1');
   ```
3. Check the result. A result that starts with `Provider account added` means that the provider
   organization is now allowed. A result that contains `is already allowed` means that it was
   allowed before.

After the provider organization is allowed, any account in the provider’s organization can share a
private listing into your VPS. Contact the provider to let them know that they can start sharing
private listings into accounts in your organization.

Repeat these steps for any other provider that you want to allow to share listings with your VPS.

## Provider: share a private listing into the VPS consumer’s VPS

Do these steps after the provider organization is allowed, as described in the previous section.

1. Create a private listing for the consumer. See [About providing VPS Private Listings](/collaboration/virtual-private-snowflake/vps-collaboration-for-providers).
   Save the listing as a draft.
2. Share the private listing into the accounts requested by the VPS consumer. The consumer is
   automatically notified.
