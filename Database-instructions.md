# Connecting to the Helsinki University PostgreSQL Database

## Connection Restrictions

You can only connect to the database from the IP address or IP range specified when ordering the database. For example, if you requested the IP range to be OpenShift, you can only connect to the database through applications running in OpenShift.

## Accessing the Database via Toolbox Pod

If you need direct access to the database, you can use this command to start a Pod in your namespace that will let you connect to the database using the psql-client:
```bash
# Start the toolbox pod in your namespace
oc run tike-toolbox -n <namespace> -ti --rm --image=quay.io/tike/ubi9-toolbox:ocp-prod-0 /bin/bash

# Once inside the pod, connect to production database
psql -U <database_name> -h possu.it.helsinki.fi

# Or connect to test database
psql -U <database_name> -h possu-test.it.helsinki.fi
```

Replace `<namespace>` with your actual OpenShift namespace and `<database_name>` with your database name.

## Connection String Format

The database connection string is in the following format:
```
postgres://<user>:<password>@<db-host>:5432/<database-name>?ssl=true
```

### Alternatively this might work:
```
psql "postgres://<user>:<password>@<db-host>:5432/<database-name>?ssl=true"
```

### Connection String Parameters

When defining the connection string, consider the following points:

* `<user>` is often the same as `<database-name>`. The correct value is usually mentioned in the confirmation email you receive when ordering the database.
* `<database-name>` is the name you requested for your database during the order process.
* `<db-host>` is **possu.it.helsinki.fi** in production and **possu-test.it.helsinki.fi** in the test environment.
* The database listens on port **5432**.
* The database connection requires an SSL connection, so the parameter `ssl=true` must be included in the connection string.