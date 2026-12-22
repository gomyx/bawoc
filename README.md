# bawoc

SSH configuration resolver tool: bawoc shows the settings that will really apply to a host and which line of which file supplied each one.

## The confusion

The client takes the first value it finds for most options, not the last, which is the opposite of nearly every other configuration format. A general `Host *` block at the top of the file therefore overrides everything written below it, and the symptom is a key that is never offered.

## Usage

```sh
bawoc build-box
bawoc --only identityfile,proxyjump deploy@gateway
bawoc --lint
```

The first form prints every option that differs from the built in default, with its file and line.

## Resolution

Include directives are expanded in place, `Match` blocks are evaluated for host, user and local user conditions and percent tokens are substituted. `Match exec` runs a shell command, so it is not executed unless you pass `--run-exec`; without it the block is shown as undetermined. Options that accumulate, such as identity files and forwards, are listed in the order they will be tried.

## Lint findings

- A wildcard block that shadows a later, more specific one.
- Identity files that do not exist or are readable by others.
- Agent forwarding enabled for every host.
- Host key checking disabled.
- Aliases defined twice.

## Why agent forwarding is flagged

Anyone with root on the remote machine can use a forwarded agent to sign as you for as long as the session is open. For reaching a host behind another, `ProxyJump` gives the same convenience without exposing the agent, and the warning says so.

## Too many authentication failures

If the agent holds many keys, a server may disconnect before the right one is offered. bawoc counts the candidates and suggests `IdentitiesOnly yes` where that would help.

## Privacy

It reads configuration files and checks permissions on keys without opening their contents. It makes no network connection. Output can be pasted into a ticket after `--redact`, which replaces hostnames and usernames with placeholders while keeping the structure.

## Comparing with ssh -G

`ssh -G` prints the final values but not where they came from. bawoc agrees with it and adds the origin, and `--verify` runs both and reports any difference.

## Exit status

Zero when resolution succeeded, one when lint found problems, two when a file could not be read.

## Canonicalisation

With `CanonicalizeHostname` enabled the client rewrites a short name into a full one and then reads the configuration a second time. This second pass can activate blocks that did not match before, which explains settings that seem to come from nowhere. bawoc prints both passes and marks which values appeared in the second.

## System wide files

The system file is read after yours, so it can only fill in options you left unset. Distributions often add their own snippets there, and they are attributed like any other source so that an unexpected setting can be traced to a package.

## Portability

Options that only one vendor's build understands are noted when the file may be shared between machines. `IgnoreUnknown` is suggested as the remedy.

## Installing

It needs only the standard library and an existing OpenSSH client for the optional comparison, and it never edits any file it reads.
