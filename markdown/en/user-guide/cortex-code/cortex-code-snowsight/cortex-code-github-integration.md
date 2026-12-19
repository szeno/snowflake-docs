# Connect CoCo in Snowsight to GitHub

## Introduction

You can connect your GitHub account to Cortex Code (CoCo) in Snowsight. After you connect, CoCo can clone your
repositories, push branches, and open pull requests on your behalf, so that you can work on code in GitHub without
leaving Snowsight.

CoCo connects to GitHub through the **Snowflake CoCo** GitHub App and OAuth. Each user authorizes CoCo with their own
GitHub account, so CoCo can access only the repositories that the user’s GitHub account can access.

Setup has two parts:

- **The integration is set up once.** The Snowflake CoCo GitHub App is installed on the GitHub account or organization
  that owns your repositories, and a Snowflake account administrator creates a security integration for it. For
  repositories in your personal GitHub account, you can install the app yourself. For instructions, see
  [set up the GitHub integration](#label-cortex-code-github-admin-setup).
- **Each user connects their GitHub account.** For instructions, see
  [connect your GitHub account](#label-cortex-code-github-user-setup).

Important

When you use this integration, you are directing Snowflake to send or receive data between the Snowflake Service and
GitHub. Snowflake is not responsible for the privacy, security, or integrity of data once it leaves the Snowflake
Service boundary. Your use of GitHub, and any data you process with it, is governed solely by the terms between you and
GitHub.

AI-generated content

AI can make mistakes. CoCo is powered by large language models (LLMs). AI-generated output (including code, commits,
branches, and pull requests) may be inaccurate, incomplete, inappropriate, or biased. Review changes before you merge
them, and apply human oversight to any decisions based on them.

For more information, see the [Legal notices](#legal-notices) at the bottom of this page.

## Set up the GitHub integration

### Before you begin

Make sure that you have the following:

- The `ACCOUNTADMIN` role in that Snowflake account.
- Permission to install GitHub Apps on the GitHub account that owns the repositories that you want CoCo to work with.
  For your personal GitHub account, you already have this permission. For a GitHub organization, you must be an
  organization owner or a repository administrator, or an owner must approve your installation request. For details,
  see [Install the Snowflake CoCo GitHub App](#label-cortex-code-github-app-install).

### Install the Snowflake CoCo GitHub App

Install the [Snowflake CoCo GitHub App](https://github.com/apps/snowflake-coco) on the GitHub account that owns the
repositories that you want CoCo to work with. That account can be your personal GitHub account or a GitHub
organization. Who can install the app depends on which account owns the repositories:

- **Repositories owned by your personal GitHub account:** You can install the app yourself. You don’t need a GitHub
  administrator.
- **Repositories owned by a GitHub organization:** A GitHub organization owner can install the app. A repository
  administrator can usually install it for the repositories that they administer, unless the organization restricts
  that.

To install the app, do the following:

1. Open the [Snowflake CoCo GitHub App](https://github.com/apps/snowflake-coco) page, and then select **Install** or
   **Configure**.
2. Select the personal account or organization that owns the repositories.
3. Choose which repositories the app can access: all repositories or only the ones that you select.
4. Select the button that GitHub shows at the bottom of the page. The button tells you whether you have permission to
   install the app:

   - **Install:** You have the required permissions. GitHub installs the app.
   - **Install and request** or **Request:** Some or all of the requested access needs approval from an organization
     owner. GitHub sends the request to the owners of the organization. The app is ready to use after an owner approves
     it.

Tip

To check whether you are an owner of a GitHub organization, open the organization’s **People** page at
`https://github.com/orgs/<organization>/people` and look at your role. If the organization’s page doesn’t show a
**Settings** tab to you, you aren’t an owner. If you aren’t an owner, you can still start the installation; GitHub sends
your request to the organization owners for approval.

### Create the security integration

Using the `ACCOUNTADMIN` role, create a security integration for GitHub, grant `USAGE` on it to the roles whose users
need GitHub access, and then enable it:

1. Create the security integration. Setting `ENABLED = FALSE` creates it in a disabled state, so that no one can use it
   until you finish granting access:

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;

   CREATE SECURITY INTEGRATION cortex_code_github_integration
     TYPE = EXTERNAL_APPLICATION
     APPLICATION_NAME = 'SNOWFLAKE$CORTEX_GITHUB'
     API_READ_ALLOWED_PREFIXES = ('https://github.com/')
     API_WRITE_ALLOWED_PREFIXES = ('https://github.com/')
     ENABLED = FALSE;
   ```

   `API_READ_ALLOWED_PREFIXES` and `API_WRITE_ALLOWED_PREFIXES` set the URL prefixes that CoCo can read from and
   write to. The `https://github.com/` prefix covers all of `github.com`. The GitHub App installation still limits which
   repositories CoCo can write to.
2. Grant the `USAGE` privilege on the integration to each role whose users need to connect to GitHub. To give every
   user in the account access, grant it to the `PUBLIC` role:

   Copy code

   ```
   GRANT USAGE ON INTEGRATION cortex_code_github_integration TO ROLE PUBLIC;
   ```
3. Enable the integration:

   Copy code

   ```
   ALTER SECURITY INTEGRATION cortex_code_github_integration SET ENABLED = TRUE;
   ```
4. Verify the integration’s properties and grants:

   Copy code

   ```
   DESCRIBE SECURITY INTEGRATION cortex_code_github_integration;

   SHOW GRANTS ON INTEGRATION cortex_code_github_integration;
   ```

## Connect your GitHub account

Before you start, make sure that an administrator has
[set up the GitHub integration](#label-cortex-code-github-admin-setup) and that your role has the `USAGE` privilege on
it.

To connect your GitHub account, do the following:

1. Sign in to Snowsight and open CoCo.
2. In the message box, select the project menu, and then select **Git settings**.

   **Agent settings** opens on the **Integrations** tab. You can also open it by selecting **Settings** »
   **Account** » **Agent settings** » **Integrations**.
3. On the **GitHub** tile, select **Connect**. GitHub opens an authorization window for **Snowflake CoCo**.
4. In the authorization window, select **Authorize**.

After you authorize, the window closes, and CoCo can access your GitHub repositories.

### Connect your GitHub account by using SQL

If you can’t use Snowsight, for example when you connect a service user or work from the command line, you can
complete the OAuth flow with SQL instead:

1. Start the OAuth flow, specifying the name of the security integration that your administrator created:

   Copy code

   ```
   SELECT SYSTEM$START_USER_OAUTH_FLOW('cortex_code_github_integration');
   ```

   The function returns a GitHub authorization URL.
2. Open the URL in a browser, and then select **Authorize**.

   GitHub redirects your browser to a Snowflake callback URL. Copy the query string from the redirected URL, which is
   everything after the `?` character. It has the form `code=<code>&iss=<issuer>&state=<state>`.
3. In the same session that you used in step 1, finish the OAuth flow by passing the query string:

   Copy code

   ```
   SELECT SYSTEM$FINISH_OAUTH_FLOW('code=<code>&iss=<issuer>&state=<state>');
   ```

Note

- Run both functions in the same session. If you start the flow in one session and finish it in another, the flow fails.
- The authorization code expires shortly after GitHub issues it. If `SYSTEM$FINISH_OAUTH_FLOW` reports that the code is
  invalid or expired, start over from step 1.

#### Use Snowflake CLI

When you run these functions with the `snow sql` command, start an interactive session so that both functions run in the
same session. Also disable SQL templating, because Snowflake CLI otherwise interprets each `&<name>` in the query string
as a template variable and fails with an error such as `SQL template rendering error: 'iss' is undefined`:

Copy code

```
snow sql --enable-templating NONE
```

## Work with a repository

To work on a repository, select the project menu in the CoCo message box, and then either select a repository from the
list or paste its name in `owner/repo` format. Then describe the task in the message box. For example:

```
Fix the failing unit test in tests/test_orders.py, then open a pull request with the fix.
```

CoCo clones the repository into its sandbox and makes the changes. CoCo can then push a branch and open a pull request
on your behalf.

## Disconnect your GitHub account

To remove CoCo’s access to your GitHub account, open **Settings** » **Account** » **Agent settings** »
**Integrations**, and then select **Disconnect** on the **GitHub** tile.

## Limitations

The GitHub integration has the following limitations:

- **Write access depends on the GitHub App installation.** CoCo can push branches and open pull requests only in
  repositories where the Snowflake CoCo GitHub App is installed. To give CoCo write access to more repositories, add
  them to the app’s installation. For repositories in a GitHub organization, you might need an organization owner to
  add them.
- **Only GitHub is supported.** The integration supports repositories on `github.com`. Other Git hosts aren’t supported.

## Related documentation

- [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight)
- [Cloud Agents](/user-guide/cortex-code/cortex-code-snowsight/cloud-agents)
- [Cortex Agents for Slack](/user-guide/snowflake-cortex/cortex-agents-slack-integration)

## Legal notices

Where your configuration of Cortex Code uses a model provided on the
[Model and Service Pass-Through Terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/ai-features/model-pass-through-terms/),
your use of that model is further subject to the terms for that model on that page.

The data classification of inputs and outputs are as set forth in the following table.

| Input data classification | Output data classification | Designation |
| --- | --- | --- |
| Usage Data | Customer Data | Covered AI Features [[1]](#footnote-1) |

Expand

Show lessSee more

[1]
Represents the defined term used in the AI Terms and Acceptable Use Policy.

For additional information, refer to [Snowflake AI and ML](/guides-overview-ai-features).
