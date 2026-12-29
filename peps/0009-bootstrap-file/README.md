---
pep: 0009
title: Bootstrap files
status: draft
authors:
  - "@The127"
approvers:
  - "@phemera-dev/maintainers"
tracking-issue: null
created: 2026-12-29
last-updated: 2026-12-29
replaces: []
superseded-by: []
---

# PEP-0009: Bootstrap files

## Summary

An operator can set up a new installation from files, the bootstrap files. Together they list the installation's first users, projects, roles and bindings. The command `authority bootstrap` reads the files, creates everything in them in one transaction and records that the installation is initialized. On an initialized installation the command changes nothing.

[PEP-0003](../0003-data-model/README.md) decided that an installation accepts bootstrap input exactly once, and left the format to a later PEP. This PEP defines the format, the command and what the command checks.

## Motivation

Today an operator sets up a new installation in two steps. First, `authority create-initial-admin` creates the first user. Then that user signs in and creates the projects, roles and bindings through the external API. A script for the second step needs the first admin's password, has to wait until the authority serves its API, and has to cope with a run that stops halfway. No command and no API call creates a second user.

An operator wants to describe that first state next to the rest of the installation, and get either all of it or nothing. The development setup has the same need: [phemera#365](https://github.com/phemera-dev/phemera/issues/365) asks for a way to create a project, an SSH asset, a role and a binding without doing it by hand.

### Goals

- Define the bootstrap files: their serialization, the shape of a document, the version, and the kinds for users, projects, roles and bindings.
- Define the command that applies the files, and what it does on an initialized installation.
- Work the same way in Kubernetes and on a machine without it.
- Guarantee that an error in a file changes nothing.
- Say how a later change adds a kind.

### Non-goals

- Changing an initialized installation from files. After the bootstrap, changes go through the external API. PEP-0003 leaves authenticated create, update and apply to a future API PEP.
- A Kubernetes operator with custom resources. Such a tool manages resources through the external API for as long as the installation runs, and it needs calls that the API doesn't have yet, like update and delete.
- Assets and their target credentials. A user from the files creates them through the API. The authority stores a target credential in a secret engine, outside the database transaction. A bootstrap with assets therefore couldn't be applied in one transaction.
- Kinds for resources that the authority doesn't have yet, like groups and organization roles. The change that adds a resource adds its kind.
- A second factor for the users in the files. See [Unresolved questions](#unresolved-questions).

## Proposal

### An example

`users.yaml` holds the users:

```yaml
apiVersion: v1alpha1
kind: User
name: alice
spec:
  passwordHash: "$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>"
```

`access.yaml` holds the projects, roles and bindings:

```yaml
apiVersion: v1alpha1
kind: Project
name: payments
---
apiVersion: v1alpha1
kind: Role
name: prod-operator
projectName: payments
spec:
  assetRules:
    - labelSelector:
        matchLabels:
          env: prod
---
apiVersion: v1alpha1
kind: Binding
projectName: payments
spec:
  roleName: project-administrator
  userName: alice
---
apiVersion: v1alpha1
kind: Binding
projectName: payments
spec:
  roleName: prod-operator
  userName: alice
```

`<salt>` and `<hash>` stand for the output of `authority hash-password`. An operator applies both files to a new installation with one command:

```sh
authority bootstrap users.yaml access.yaml
```

Afterwards `alice` can sign in with her local password. The first binding makes her an administrator of the project `payments`. The second gives her the role `prod-operator`, which lets her open sessions to the assets with the label `env=prod` once the project has some.

### The files

A bootstrap file is a stream of YAML documents. Each document describes one resource and has up to five fields:

- `apiVersion` is the version of the format. This PEP defines `v1alpha1`.
- `kind` says what the document describes.
- `name` is the resource's name.
- `projectName` names the project that the resource belongs to. Only the kinds that belong to a project have it.
- `spec` holds everything else.

A field has the name that the same value has in the JSON form of the external API, for example `matchLabels` and `roleName`, and the command checks it with the API's rules. The documents have their own schema all the same, separate from the API's request messages.

The command takes one or more paths, and all the files together are one set. A path is a file or a directory. From a directory the command reads the files whose names end in `.yaml` or `.yml`. It doesn't read subdirectories, and it skips names that start with a dot. A file that is given directly can have any name. This fits a Secret or a ConfigMap that Kubernetes mounts as a directory, and a directory under `/etc` on a machine.

How an operator splits the documents is up to them. A file with `User` documents holds password hashes and is a secret. If the users are in a file of their own, more people can read the projects, roles and bindings. The command accepts every kind in every file. Someone who can change any of the files can add a user and a binding, so every file needs the same protection against changes as the file with the users.

Documents refer to each other by name. Their order doesn't matter, and neither does the file they are in. Every project, role and user that a document names has to be in one of the files. The one exception is a project's `project-administrator` role, which the authority creates together with the project.

The command checks all files before it reports, and it refuses a file that it doesn't fully understand. [Validation](#validation) lists the errors.

### Users and their passwords

A `User` document holds the user's local password as an argon2id hash in PHC string format, as PEP-0003 decided. The command refuses any other value, which includes a plaintext password. A new command prints a hash that the bootstrap accepts:

```sh
authority hash-password
```

It asks for the password twice, or reads it from the first line of stdin, and applies the same rules as `create-initial-admin`: at least 15 characters, at most 1024 bytes, and Unicode NFKC normalization. It needs no database and reads none of the authority's settings.

Each person creates their own hash and gives the operator only the hash. A hash from another tool works if it meets the rules in [Password hashes](#password-hashes) and the tool hashed the NFKC form of a password of at most 1024 bytes. Note that nobody can tell from a hash how long the password is or which form it had.

The files must hold at least one user. Otherwise nobody could sign in to the initialized installation, and `create-initial-admin` refuses to run on one.

### Projects

When a user creates a project through the API, the authority also creates the project-administrator role and gives it to that user. A bootstrap has no such user. The command creates the project and the role, and the files have to give the role to someone: each project needs at least one `Binding` document for `project-administrator`. Without it, nobody could create roles or bindings in the project. A `Role` document can't use that name.

### Applying the files

`authority bootstrap <path>...` uses the same `PHEMERA_AUTHORITY__DATABASE__URL` as the authority. Like `authority migrate` and `create-initial-admin`, it does its work and exits, and it fails at once if the database isn't ready. `authority migrate` has to run before it, even when `PHEMERA_AUTHORITY__DATABASE__MIGRATE_ON_START` is `true`, because that setting migrates only when the authority starts. The authority that serves the APIs never reads a bootstrap file.

| The installation | The files | What the command does |
|---|---|---|
| isn't initialized | are valid | Creates everything, records that the installation is initialized, logs what it applied, and succeeds. |
| isn't initialized | have an error | Lists the errors, changes nothing, and fails. |
| is initialized | aren't applied | Changes nothing, logs when and how the installation was initialized and that the files weren't applied, and succeeds. |

After a successful bootstrap the command logs each file it applied with the number of documents of each kind, the names of the users it created, and the entries of a directory that it skipped.

PEP-0003 says that the authority rejects bootstrap input after initialization. Here that means that the command applies none of it and says so. It doesn't fail, so a second run does no harm.

The bootstrap runs once, when phemera is installed, and the authority's start doesn't depend on it. In Kubernetes, a Job runs the command with the files from Secrets and ConfigMaps. The authority's image has no shell, so the Job runs `authority migrate` in an init container and `authority bootstrap` in its main container. Without Kubernetes, the operator runs the two commands once, when the database is up. In both cases the operator deletes the files afterwards. In Kubernetes that means the Secrets, the ConfigMaps and the Job, because deleting a Job doesn't delete what it mounted.

`create-initial-admin` remains the alternative that PEP-0003 describes. An installation is initialized by exactly one of the two.

### User stories

- An operator installs phemera in Kubernetes with a Job that applies `users.yaml` from a Secret and `access.yaml` from a ConfigMap. When the Job has finished and the authority is up, `alice` can sign in.
- An operator installs the authority as a systemd service on a machine and runs `authority migrate` and `authority bootstrap /etc/phemera/bootstrap` before the first start. The directory holds one file for each project and one for the users.
- A developer starts the development setup on a new database. It applies a bootstrap file, and then creates the SSH asset for the development target through the API as the user from the file.

### Risks and mitigations

- An operator expects a changed file to take effect. The command says on every run against an initialized installation that it didn't apply the files, and the docs say that the files are applied once.
- The users in the files are the only users for now. Until [phemera#231](https://github.com/phemera-dev/phemera/issues/231) adds a way to create users, a user who is missing from the files can't be added.
- A run against an empty database initializes it. If a database is lost or replaced and the command runs again, it applies the files as they are then. Someone who can't write to the database may have changed a file or added one to a directory, and a file may name users who have left. This is why the command runs once and the files are deleted afterwards. A deployment tool that keeps the Secrets, the ConfigMaps and the Job, or creates them again, leaves this risk open. With such a tool the Job has to run only when phemera is installed, and not on an upgrade.
- A file that doesn't belong there ends up in a directory and is applied. The command reads only names that end in `.yaml` or `.yml`, and it logs the files it applied and what each of them held.

## Design details

### When an installation is initialized

An installation counts as initialized if the initialization record exists, or if the database holds a user or a project.

The bootstrap writes the initialization record in the same transaction as the resources, and `create-initial-admin` writes it too. The record holds the time and the way the installation was initialized: `bootstrap`, `create-initial-admin`, or `migration` for an installation that was in use before the record existed.

The record alone would miss an installation whose first user was created by an older release. The data alone would make an installation count as new again once its last user and project are deleted. `create-initial-admin` uses the same rule. Today it refuses to run only when a user exists.

### How a bootstrap runs

1. The command checks whether the installation is initialized. If it is, the command logs that and exits without reading the files. If no initialization record exists, it logs that the installation holds a user or a project.
2. The command reads the files and validates every document. If it finds errors, it lists them and fails.
3. In one transaction, the command checks again that the installation isn't initialized. Then it adds the users, the projects with their project-administrator roles, the roles and the bindings, and it writes the initialization record. If the installation was initialized since step 1, the command changes nothing, logs the same as in step 1 and succeeds.

The first write of that transaction takes the lock that `create-initial-admin` takes today before it adds the first user, which [PEP-0006](../0006-authority-storage/README.md) describes. Of two runs at the same time, one applies its files and the other finds the installation initialized in step 3. The same holds for a bootstrap and an older release's `create-initial-admin`.

The rules for the form of names and labels are part of the API's request messages, and the authority's server checks them before it calls its logic. The command builds the request message from each `Project`, `Role` and `Binding` document and runs the same check on it. The rules then exist in one place. No request creates a user, so the command checks a user's name with the function that `create-initial-admin` uses.

The command can't call the authority's logic as it is today. Creating a role or a binding checks the signed-in user's permissions, each create call commits a transaction of its own, and creating a project binds its creator. The implementation splits each call into a part that builds the records and a part that checks permissions and commits. The API and the bootstrap then build records with the same code, and the bootstrap puts all of them into one transaction.

### Validation

These are errors:

- a path that is neither a file nor a directory, a file that can't be read, and a directory without a file that ends in `.yaml` or `.yml`
- an `apiVersion` or a `kind` that the command doesn't know
- a field that the kind doesn't have, a required field that is missing, and a key that appears twice
- a key without a value. A label selector that selects every asset is written as `labelSelector: {}`.
- a value of the wrong type, and a flag that isn't `true` or `false`
- an anchor, an alias, a merge key or an explicit tag like `!!str`
- a value that the API would refuse, like a malformed name or more than 64 asset rules in a role
- two documents for the same resource, in one file or in two, which includes a file that is given twice, and a `Role` document named `project-administrator`
- a name that no file defines, no user in any file, and a project without a binding for `project-administrator`
- files that are larger than 1 MiB together. The command stops reading at that size.

Names are compared without regard to case, as the authority's database does, so `alice` and `Alice` are the same user. For letters outside ASCII the database's result depends on its locale, so the database's unique index decides. If it finds two names equal that the validation didn't, the transaction fails and nothing is applied. A user's name must not be empty, start or end with whitespace, or contain NUL, which is the rule that `create-initial-admin` applies. The command skips a document without content. It reports a YAML syntax error alone for its file, because it can't read anything after it in that file.

The command checks each document as a tree of YAML nodes. If it decoded a document straight into typed values, the YAML library would turn a number into a name and accept an alias or a key without a value.

The command writes its own error messages, because the YAML library's messages can quote the value they complain about. A message names the file and the line of the document's first key and, where they are valid, the document's kind and name, the field, and a name that no file defines. A user's name appears in quotes with control characters escaped. A password that someone put into the wrong field is a valid user name, so the name of a `User` document and the `userName` of a binding appear only when the document has no other error. A `userName` that no file defines is still printed. A message never contains a password hash, an unknown key, a value that the command couldn't check or the detail of a database error.

### Password hashes

A hash must be argon2id in version 19 with the parameters `m=65536,t=3,p=4`, a salt of at least 16 bytes and a hash of exactly 32 bytes. These are the parameters that the authority hashes with, the second recommended option of [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106.html). Sign-in already refuses higher parameters, which bounds the work of one sign-in, and a bootstrap refuses lower ones as well. The command decodes a hash with the code that sign-in uses, so a user from the files can't end up with a hash whose format sign-in refuses.

Sign-in applies NFKC normalization to the password and refuses one that is longer than 1024 bytes. A hash from another tool has to come from a password in that form. The bootstrap can't check this, and a user whose hash fails it can never sign in.

### The kinds of `v1alpha1`

| Kind | `name` | `projectName` | `spec` |
|---|---|---|---|
| `User` | required | none | `passwordHash`, required |
| `Project` | required | none | none |
| `Role` | required | required | optional. `permissions` holds the flags `createRoles`, `escalate`, `createBindings`, `bind`, `createAssets` and `updateAssetLabels`, and a flag that is left out is `false`. `assetRules` is a list, and each entry needs a `labelSelector`, which can hold `matchLabels`. |
| `Binding` | none | required | `roleName` and `userName`, both required |

A binding has no name in the authority today. Two `Binding` documents with the same project, role and user describe the same resource.

### Versions and new kinds

A change that adds a resource or a field to the authority adds it to the format, in the same change as the API. While the version is `v1alpha1`, the format can change in incompatible ways between releases. This costs little, because a bootstrap file is read once, by the release that is being installed.

### Audit

[PEP-0008](../0008-audit-log/README.md) requires that an action and its audit event are written in one transaction. Once the audit log exists, the bootstrap's transaction also writes an event for the bootstrap and the events for the resources it creates, and `create-initial-admin` does the same. No user performs a bootstrap, and PEP-0008 leaves open what an event holds as its actor then. Until the audit log exists, the initialization record and the command's log show when and how an installation was initialized and which users the bootstrap created. Nothing shows which roles and bindings came from the files.

### Changes to other PEPs

PEP-0003 needs these changes when this PEP is merged:

- The section on declarative configuration points to this PEP for the format. Its example puts a user's hash under `spec.localLogin`, and this PEP uses `spec.passwordHash`.
- The sentence that the authority rejects later bootstrap input says that the input isn't applied and that the command doesn't fail.
- A project from a bootstrap file gets its administrator from a binding in the files.
- The rule that a bootstrap refuses a user with a local password and no second factor applies from the release in which the authority has a second factor.
- Its security section says that a bootstrap rejects hashes below the configured security policy. This PEP has fixed parameters and no setting for them, and a bootstrap refuses higher parameters too.

[PEP-0006](../0006-authority-storage/README.md) needs one change. Its example for a condition that needs an advisory lock is the first user, who may only be added while the users table is empty. The condition becomes that the installation isn't initialized, and the same write adds the initialization record.

## Security considerations

- Trust boundaries: the command needs the database URL and the files, and it isn't reachable through either API. Whoever can run it can already write to the database. The author of a file can be someone with less access. A file names no other files and holds nothing that is executed, but the files decide who gets access whenever they are applied to an empty database. The command applies every bootstrap file in a directory and accepts every kind in every file. Whoever can write to that directory or change one of the files is an author too. In Kubernetes that is everyone who can change one of the mounted Secrets or ConfigMaps.
- Privilege: a bootstrap creates roles and bindings without the `escalate` and `bind` checks of PEP-0003, because no user exists yet who could hold those permissions. The files need the same review as any change that gives access. Until [phemera#225](https://github.com/phemera-dev/phemera/issues/225), a `User` document alone gives access, because every signed-in user can create a project.
- Credentials and secrets: a file with `User` documents is a secret, because a hash allows guessing the password offline. A user from the files signs in with the password alone for now, and the authority has no call yet that changes a password. A hash therefore stays valid as long as its user exists. The operator keeps such a file in a Kubernetes Secret, or in a file that only the account that runs the command can read and write, in a directory that only that account can write to, and puts it into Git only in encrypted form. Copies in backups or in the history of a deployment tool outlive the deleted file. If the operator creates a user's hash, the operator knows the password, and what they do with it appears in the audit log under that user's name.
- Second factor: PEP-0003 requires that a bootstrap refuses a user with a local password and no second factor. The authority has none yet, so a user from a `v1alpha1` file signs in with the password alone, like the first admin today. Once the authority has a second factor, such a user can't sign in before a factor is enrolled.
- Audit: see [Audit](#audit). Anyone who can write to the database can delete the initialization record, and the users and projects too. The record only guards against a second bootstrap by mistake.
- Failure behavior: an error in a file or in the transaction leaves the installation without a user and without access. If the connection is lost while the transaction commits, the command reports an error although the commit may have succeeded, and the next run shows which it was.
- Threat model: a malicious requester, a compromised approver and a compromised gateway or worker have no access to the database and can't reach the command. Someone who can change a file, or add one to a directory, before the files are applied decides who gets access. Someone who can read a file with `User` documents can try to guess the passwords. The command opens no new kind of connection, so a network attacker can do no more against it than against the authority.

## Compatibility and upgrade

A migration adds the initialization record. An installation that already holds a user or a project gets a record that says `migration`, with the time of the migration. `create-initial-admin` behaves as before, with one difference: it also refuses to run on an installation that has no user but holds a project or an initialization record.

During a rolling upgrade, an older release can run against the new schema. Its `create-initial-admin` creates a user and writes no record, and the installation counts as initialized because it holds a user. The older release doesn't know the record, so on an installation with a record and no user its `create-initial-admin` would still create one. After a downgrade, the older release looks only at the users, as before.

No existing file has to keep working. A release refuses a file with an `apiVersion` that it doesn't know, and the error names the versions it accepts.

## Test plan

- Unit tests for parsing and validation: every kind, every error that [Validation](#validation) lists, and what an error message contains. A fuzz test for the parser.
- Tests that the same documents give the same result as one file, as several files and as a directory, and that the command skips the other entries of a directory.
- One table of valid and invalid names and labels, run through the API and through a bootstrap file, with the same result expected from both.
- Password hashes: every accepted hash passes sign-in's check, and `authority hash-password` applies the password rules.
- Database tests: a bootstrap creates everything or nothing, a failed one can be repeated, two at the same time initialize the installation once, and a run on an initialized installation changes nothing.
- Database tests for the two conditions and the lock: a user without a record, a project without a record and a record without a user or a project all count as initialized, the migration writes the record, and a bootstrap can't succeed next to a first user that is added the way an older release adds it.
- An end-to-end test that applies bootstrap files, signs in as a user from them and creates an asset in a project from them.

## Rollout

The command is new and the API behaves as before, so there is no feature flag. The work can be merged in these steps, each with its tests and docs:

1. The initialization record, and `create-initial-admin` uses the new rule.
2. Splitting the logic that creates projects, roles and bindings.
3. `authority hash-password`.
4. `authority bootstrap` with the four kinds, a docs page for it, and updated glossary entries for the first admin and the project-administrator role.
5. The development setup applies a bootstrap file to a new database. It creates the password hash when it starts, so the repository holds no valid hash of a known password. phemera#365 asks for two things that this step doesn't give: a recipe that the developer starts on purpose, and one that also seeds a development database that is already in use.

## Drawbacks

- The format is a second schema next to the API. Every new resource needs a kind, its validation and its tests.
- The files are applied once. An operator who expects the installation to follow them, as they know it from Kubernetes manifests, is surprised.
- A new installation can't be set up completely from the files. Someone has to create its assets through the API.
- The authority's logic for creating resources has to be restructured before the command can use it.

## Alternatives

Other tools with a database and an API solve this with a step that runs once. Boundary seeds a new database with [`boundary database init`](https://developer.hashicorp.com/boundary/docs/commands/database/init), which its [Helm chart](https://developer.hashicorp.com/boundary/docs/deploy/helm-chart/controller-values) runs in a Job when it is installed. Zitadel reads the settings for its first instance [only during the initial setup](https://zitadel.com/docs/self-hosting/deploy/compose). Teleport's [`--bootstrap`](https://goteleport.com/docs/reference/cli/teleport/) file is ignored on an initialized cluster. OpenBao applies its [`initialize`](https://openbao.org/docs/configuration/self-init/) configuration once and [gives as its reason](https://openbao.org/blog/features-declarative-configuration/) that nobody should be able to give themselves access later by changing the configuration.

- A script that calls the external API, which is one way to build what phemera#365 asks for. It needs `create-initial-admin` first and the password where the script runs, and a run that fails halfway leaves a part of the state behind.
- One file only. A file with password hashes is a secret, so the projects, roles and bindings in it couldn't be reviewed in plain form. Kubernetes also mounts a Secret or a ConfigMap as a directory of files.
- Let the authority read the files when it starts. They would be mounted into every replica for as long as the installation exists.
- Run the command before every start of the authority. The command and `authority migrate` fail at once when the database isn't ready, so an authority that waits for a late database today would stay down. The files would also have to stay in place.
- Fail on an initialized installation, always or only for files that differ from the ones that were applied. A tool that repeats the steps of the installation would report a failure although nothing is wrong. To notice a changed file, the command would need a stored digest, and there's nothing to compare it with once the files are deleted.
- Apply the files on every start and make the installation follow them. PEP-0003 decided against this. The files and the API would both decide what the installation holds, and they can disagree.
- A Kubernetes operator with custom resources for the first setup. It would work only in Kubernetes, and it would keep a credential for the API or access to the database for as long as it runs.
- Assets in the bootstrap files. A document would name a file with a target credential, the command would store it in the secret engine before the transaction, and a failed run would leave it there. A later version can add this as a kind.
- Other shapes for the documents. One YAML document with a list for each kind is shorter, but documents that stand on their own can later be used for single resources. Kubernetes-style `metadata` suggests fields like `namespace` that phemera doesn't have. The API's request messages as documents would need no second schema, but no request creates a user.

## Unresolved questions

- How does a user from a bootstrap file get a second factor? The file could hold a TOTP secret, or the user could have to enroll a factor at the first sign-in. The authentication PEP has to answer this, and `v1alpha1` gets the field then.
- [phemera#225](https://github.com/phemera-dev/phemera/issues/225) will allow only users with an organization role to create projects. What must the files hold then? They probably need at least one organization binding for a user in them. The change that adds organization roles adds their kinds and this rule.
- How does an operator get access back when no user from the files can sign in anymore, for example after a lost password? The bootstrap can't run again, and neither can `create-initial-admin`.

## Implementation history

- 2026-12-29: First draft.
