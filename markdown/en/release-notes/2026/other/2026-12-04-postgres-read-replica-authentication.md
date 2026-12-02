# Dec 4, 2026: Snowflake Postgres read replicas follow authentication changes on the leader

When you change `AUTHENTICATION_AUTHORITY` or `AUTHENTICATION_PROPERTIES` on a Snowflake Postgres
leader instance, Snowflake now applies the same change to each of its read replicas. Previously, a
change on the leader stayed on the leader, and you repeated it on each replica.

You can no longer set or unset `AUTHENTICATION_AUTHORITY` or `AUTHENTICATION_PROPERTIES` on a read
replica. Make the change on the leader instead. A replica whose authentication settings differ from
its leader’s keeps them until the next authentication change on the leader.

Forks are unchanged. A fork copies the source instance’s authentication settings when it is created
and is independent after that.

For more information, see
[Read replicas and forks](/user-guide/snowflake-postgres/postgres-authentication#label-sfpg-external-oauth-replicas).
