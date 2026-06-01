# Local SpiceDB With zed CLI

This guide starts a local SpiceDB server without Docker and uses the `zed` CLI to validate and verify the `sg-poc` schema.

## 1. Add The AuthZed Binaries To PATH

Run this in every new terminal session, or add it to `~/.zshrc`.

```sh
export PATH=$PATH:/Users/ramkumarkb/bin/authzed/spicedb_oss
export PATH=$PATH:/Users/ramkumarkb/bin/authzed/zed
```

Confirm both tools are available:

```sh
spicedb version
zed version
```

## 2. Start SpiceDB Locally

From any terminal:

```sh
spicedb serve \
  --grpc-preshared-key localdevsecret \
  --http-enabled true
```

Keep this terminal open. This runs SpiceDB with the default in-memory datastore, so schema and relationships are lost when the process exits.

Useful local endpoints:

- gRPC: `localhost:50051`
- HTTP gateway: `localhost:8443`

## 3. Configure zed For The Local Server

Open a second terminal and go to the project root:

```sh
cd /Users/ramkumarkb/dev/smbc/spicedb-poc
```

You can either pass connection flags on every command:

```sh
zed --endpoint localhost:50051 --token localdevsecret --insecure schema read
```

Or create a reusable local context:

```sh
zed context set local-spicedb localhost:50051 localdevsecret --insecure
zed context use local-spicedb
```

After using the context, commands can omit `--endpoint`, `--token`, and `--insecure`.

## 4. Validate The Schema

Run validation before writing the schema to SpiceDB:

```sh
zed validate --fail-on-warn zanzibar/sg-poc.zaml
zed validate --fail-on-warn zanzibar/koi-tea.zaml
zed validate --fail-on-warn zanzibar/luckin-coffee.zaml
```

This checks the schema, sample relationships, and expected permission results in the validation files.

## 5. Write The Schema

```sh
zed schema write zanzibar/sg-poc.zed
```

Read it back to confirm SpiceDB accepted it:

```sh
zed schema read
```

## 6. Add Sample Relationships

Create the KOI-Tea and Luckin-Coffee role assignments:

```sh
zed relationship touch sgpoc/corporate:koi-tea store_supervisor sgpoc/user:koi-supervisor
zed relationship touch sgpoc/corporate:koi-tea store_manager sgpoc/user:koi-store-manager
zed relationship touch sgpoc/corporate:koi-tea area_manager sgpoc/user:koi-area-manager

zed relationship touch sgpoc/corporate:luckin-coffee store_supervisor sgpoc/user:luckin-supervisor
zed relationship touch sgpoc/corporate:luckin-coffee store_manager sgpoc/user:luckin-store-manager
zed relationship touch sgpoc/corporate:luckin-coffee area_manager sgpoc/user:luckin-area-manager
```

Create one payment and approval decision for each corporate:

```sh
zed relationship touch sgpoc/payment:koi-payment-001 corporate sgpoc/corporate:koi-tea
zed relationship touch sgpoc/payment:koi-payment-001 creator sgpoc/user:koi-supervisor
zed relationship touch sgpoc/approval_decision:koi-payment-001-decision payment sgpoc/payment:koi-payment-001
zed relationship touch sgpoc/approval_decision:koi-payment-001-decision actor sgpoc/user:koi-store-manager

zed relationship touch sgpoc/payment:luckin-payment-001 corporate sgpoc/corporate:luckin-coffee
zed relationship touch sgpoc/payment:luckin-payment-001 creator sgpoc/user:luckin-supervisor
zed relationship touch sgpoc/approval_decision:luckin-payment-001-decision payment sgpoc/payment:luckin-payment-001
zed relationship touch sgpoc/approval_decision:luckin-payment-001-decision actor sgpoc/user:luckin-store-manager
```

Inspect the relationships:

```sh
zed relationship read
```

## 7. Verify Permission Checks

Store supervisors can create payments:

```sh
zed permission check sgpoc/corporate:koi-tea create_payment sgpoc/user:koi-supervisor
```

Store managers can approve and reject payments:

```sh
zed permission check sgpoc/payment:koi-payment-001 approve sgpoc/user:koi-store-manager
zed permission check sgpoc/payment:koi-payment-001 reject sgpoc/user:koi-store-manager
```

Store supervisors cannot approve or reject payments:

```sh
zed permission check sgpoc/payment:koi-payment-001 approve sgpoc/user:koi-supervisor
zed permission check sgpoc/payment:koi-payment-001 reject sgpoc/user:koi-supervisor
```

Area managers can view payments and approval decisions:

```sh
zed permission check sgpoc/payment:koi-payment-001 view sgpoc/user:koi-area-manager
zed permission check sgpoc/approval_decision:koi-payment-001-decision view sgpoc/user:koi-area-manager
```

Tenant isolation should deny Luckin users access to KOI resources:

```sh
zed permission check sgpoc/payment:koi-payment-001 view sgpoc/user:luckin-area-manager
zed permission check sgpoc/payment:koi-payment-001 approve sgpoc/user:luckin-store-manager
zed permission check sgpoc/approval_decision:koi-payment-001-decision view sgpoc/user:luckin-area-manager
```

## 8. Debug Why A Permission Is Granted Or Denied

Use `expand` to see the permission tree:

```sh
zed permission expand sgpoc/payment:koi-payment-001 view
```

Use `lookup-resources` to find resources visible to a subject:

```sh
zed permission lookup-resources sgpoc/payment view sgpoc/user:koi-area-manager
```

Use `lookup-subjects` to find subjects with access to a resource:

```sh
zed permission lookup-subjects sgpoc/payment:koi-payment-001 view sgpoc/user
```

## 9. Stop And Reset

Stop the `spicedb serve` terminal with `Ctrl-C`.

Because this local setup uses the in-memory datastore, restarting SpiceDB gives you a clean empty instance. Re-run:

```sh
zed schema write zanzibar/sg-poc.zed
```

Then add the sample relationships again.
