# Connecting to the Helsinki University PostgreSQL Database

## Connection Restrictions

You can only connect to the database from the IP address or IP range specified when ordering the database. For example, if you requested the IP range to be OpenShift, you can only connect to the database through applications running in OpenShift.

## Accessing the Database via Toolbox Pod

1. Log in to OpenShift
    * Open OpenShift console (test or prod) in your browser.
      ```bash
      #prod
      https://console-openshift-console.apps.ocp-prod-0.k8s.it.helsinki.fi/add/all-namespaces
      ```
      ```bash
      #test
      https://console-openshift-console.apps.ocp-test-0.k8s.it.helsinki.fi/add/all-namespaces
      ```
    * Click your username and select “Copy login command.”
    * Choose the SSO login option, then click “Display Token.”
    * Copy the oc login ... command and paste it into your terminal to log in.

2. Access the Toolbox Container There are two options depending on whether the tike-toolbox pod already exists:

```bash
# Option A: Toolbox already exists
oc exec -it tike-toolbox -n timed-parsons -- /bin/bash
```
```bash
# Option B: Toolbox does not exist, run the following command to create and access it 
oc run tike-toolbox -n timed-parsons -ti --rm --image=quay.io/tike/ubi9-toolbox:ocp-test-0 /bin/bash
```

3. Connect to the Database
    * Once inside the bash shell, go to OpenShift → Workloads → Secrets.
    * Open database-credentials and copy the value of DATABASE_URL.
    * Paste the URL into a text editor so you can modify it.
    * Ensure the format matches the following example (add psql, add quotes, edit the first part so it's postgres, edit ssl-> sslmode):  
    ```bash
    #exanple
    psql "postgres://...?sslmode=require"
    ```
    * Make sure that you are using Straight quotes (normal quotes)
    * Paste the final command into the terminal to connect to the database.
4. Exit
    * To exit the database: \q 
    * To exit the bash shell: exit
 