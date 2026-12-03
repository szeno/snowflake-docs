# Enabling the use of VPS Private Listings by using SQL

This topic explains how to enable using VPS Private Listings with the use of
security tokens.

## SQL Reference: Functions

Programmatically enabling sharing between one or more VPS environments requires
the use of system functions to generate or accept a security token. The token
contains information about the provider and is valid for one week after it is created.

### Enable the provisioning of VPS Private Listings by using SQL

When you want to enable sharing with a consumer, use the following system function
to generate a token to give to the new consumer.

For information about this function, see
[SYSTEM$GENERATE\_CROSS\_REGION\_GROUP\_SHARING\_TOKEN](/sql-reference/functions/system_generate_cross_region_group_sharing_token).

1. Call the SYSTEM$GENERATE\_CROSS\_REGION\_GROUP\_SHARING\_TOKEN function to generate a secure token
   with information about your organization. The token is valid for valid for one week.

   Copy code

   ```
   CALL SYSTEM$GENERATE_CROSS_REGION_GROUP_SHARING_TOKEN('PUBLIC_PROVIDER');
   ```
2. Create a private listing for the consumer. See [About providing VPS Private Listings](/collaboration/virtual-private-snowflake/vps-collaboration-for-providers).
   Save the listing as a draft.
3. After the VPS consumer contacts you to let you know that you have permission to
   share listings with them, share the private listing into the accounts requested
   by the VPS consumer. The consumer is automatically notified.

### Enable the consumption of VPS Private Listings by using SQL

Before you begin, you must collect a security token which
contains information about the provider. The token is valid for one week after
the provider creates it. The provider should contact you to give you the token.

After you enable collaboration with a specific provider, allow the provider to share listings
with your VPS.

Switch to the ORGADMIN role to perform these steps. If you don’t have access to the
ORGADMIN role, contact your organization administrator.

For information about this function, see
[SYSTEM$ALLOW\_PROVIDER\_TO\_SHARE\_INTO\_VPS](/sql-reference/functions/system_allow_provider_to_share_into_vps).

1. Call the SYSTEM$ALLOW\_PROVIDER\_ORG\_SHARING\_INTO\_VPS function, passing in the security token
   and the string DRY\_RUN to confirm that the function adds the provider you intend:

   Copy code

   ```
   SELECT SYSTEM$ALLOW_PROVIDER_ORG_SHARING_INTO_VPS('<token>', 'DRY_RUN');
   ```
2. If the provider name that you expect to see is listed in the output, call the system
   function without using DRY\_RUN to allow the provider to share listings with your
   VPS account:

   Copy code

   ```
   select system$allow_provider_org_sharing_into_vps('<token>');
   ```
3. After you call the
   SYSTEM$ALLOW\_PROVIDER\_ORG\_SHARING\_INTO\_VPS function, any account with a provider profile in the
   provider’s organization can share a private listing into your VPS.
   This change should propagate through the system in less than 12 hours. Contact the provider to
   update them on your progress. The provider needs to know that they will be able to
   start sharing private listings into accounts in your organization.

Repeat these steps for any other provider that you want to allow to share listings with your VPS.
