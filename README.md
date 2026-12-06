# OpenBao service for Kubernetes on Wodby

Run OpenBao, the open-source, Vault-compatible secrets manager, as a service for Kubernetes applications managed by
Wodby.

This repository defines the Wodby service manifests and operational
configuration for OpenBao.

- [Browse Wodby services](https://wodby.com/services)
- [Wodby service documentation](https://wodby.com/docs/2.0/services/)
- [Service manifest reference](https://wodby.com/docs/2.0/services/template/)

## Wodby stacks using this service

- [OpenBao application stack](https://github.com/wodby/stack-openbao)

## Service overview

| Property | Manifest configuration |
| --- | --- |
| Service name | `openbao` |
| Type | Service |
| Versions | `2.7` by default |
| Workloads | `main` (Statefulset, primary) |
| Containers | `openbao` using `openbao/openbao` |
| Endpoints | `openbao`: HTTP 8200 (main, public) |
| Service links | None |
| Application build | Not buildable from application source |
| Helm | chart `oci://registry-1.docker.io/wodby/stateful`; version `0.4.0` |
| Configuration and operations | 1 volumes, 1 configs |

## Sign in

OpenBao answers at the service's HTTPS domain, with the web UI at `/ui/`. The first deployment creates the `admin`
user with the **Admin password** you set; sign in with the **Username** method. The password setting is used only
once; change the password in OpenBao afterwards.

A KV version 2 secrets engine is enabled at `secret/`. Give applications their own auth method and policy, such as
AppRole, rather than the admin user.

## Unsealing and backups

OpenBao unseals itself on every start with a key Wodby generates for the service (token `seal_key`). Never change
that key: OpenBao can't unseal its data with another one.

Wodby doesn't back up OpenBao. Save Raft snapshots with `bao operator raft snapshot save`; restoring one needs the
same seal key.

## Use this service

Use this service through [OpenBao application stack](https://github.com/wodby/stack-openbao), or reference
`openbao` from a custom Wodby stack.

A service is a reusable component and does not deploy by itself. The stack
defines its links, settings, versions, resources, and relationship to the rest
of the application.

## Maintain a custom version

1. Fork this repository.
2. Edit the service manifest and referenced files.
3. Import the repository as a [Git-backed service](https://wodby.com/docs/2.0/services/create/#create-a-git-backed-service).
4. Reference the service from a stack manifest.

Keep service, workload, container, endpoint, link, volume, config, and
derivative names stable unless dependent stacks and app-level overrides are
updated at the same time.

Validate the manifests with:

```bash
wodby service validate-manifest service.yml --org <org-id> --include GUIDANCE.md
```

See the [service manifest reference](https://wodby.com/docs/2.0/services/template/) and the [managed services index](https://github.com/wodby/services).
