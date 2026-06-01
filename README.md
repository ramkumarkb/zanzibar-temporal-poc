# SpiceDB POC

Local SpiceDB setup for iterating on an authorization schema with Docker Desktop.

## Start SpiceDB

```sh
make up
```

SpiceDB listens on:

- gRPC: `localhost:50051`
- HTTP gateway / dev UI surface: `https://localhost:8443`

The local preshared key is `localdevsecret`. This setup uses SpiceDB's in-memory datastore, so data is reset when the container is recreated.

## Validate And Load The Schema

```sh
make validate
make schema-write
```

The schema is in `schema/poc.zed`, and validation examples live in `schema/poc.zaml`.

## Seed Example Relationships

```sh
make seed
```

The seeded graph models:

- `alice` owns organization `acme`
- `bob` belongs to group `eng`, which is a member of `acme`
- `carol` edits project `payments`
- `dave` can directly view document `runbook`

## Try Permission Checks

```sh
make check
```

For host-side client code, connect to `localhost:50051` with TLS disabled and token `localdevsecret`.

With a locally installed `zed`, the equivalent command shape is:

```sh
zed --endpoint localhost:50051 --token localdevsecret --insecure permission check poc/document:runbook view poc/user:alice
```

## Schema Notes

The starter model is intentionally conservative:

- permissions fail closed by default
- relations are nouns, permissions are verbs
- hierarchy traverses to permissions, for example `parent->view`
- there is no wildcard public access
- there are no deny lists or caveats yet

Before this becomes the real POC schema, decide whether your app's resources are actually `organization -> project -> document`, whether groups are managed inside the app or by an external IdP, and whether any permissions need runtime caveats such as IP, region, or time.
