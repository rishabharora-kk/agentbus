# Working on this fork

The root `CLAUDE.md` is a symlink to `AGENTS.md`, upstream's rules. Keep it a
symlink and read it first: the layering, the fixed-wording errors, "headers
never reach events or logs" and the one-gateway rule are enforced in review
and partly by tests. This file only adds what a fresh session in this fork
needs on top of that.

## Branches

- `main` mirrors `StaysUp/agentbus` byte for byte. Never commit to it; sync
  it from upstream with a fast-forward only.
- Fork-only work (docs, fixes, experiments) goes on its own branch.
- License is FSL-1.1-ALv2: internal use is fine, offering it commercially
  as a competing product or service is not until each version converts to
  Apache 2.0 two years after release.

## Toolchain

- Go 1.27.1 exactly (`go.mod`). With an older Go, set
  `GOTOOLCHAIN=go1.27.1` and let it download.
- `make test`: unit tests only, about two minutes.
- `make gate`: gofmt, vet (with and without `-tags integration`),
  `go test -race -tags integration -timeout 40m ./...`, build. CI runs
  exactly this on ubuntu and macOS. Expect 20 minutes or more; run it before
  every commit anyway.
- Wall tests need `node` plus the sandbox tools (srt, bubblewrap, socat) or
  the release bundle; without them they skip, so a green run on a bare box
  does not prove the wall works.
- The network-jail tests need the AppArmor profile on Ubuntu 24.04 (see the
  `apparmor` job in `.github/workflows/ci.yml`).

## Test gotchas

- Do not run the tests as root. Root ignores the unreadable and read-only
  folders the tests set up, including the ones `cmd/agentbus`'s wall
  stand-in uses to fake the sandbox self-check, so as root every Copy turn
  is refused ("srt ran, but a write outside its wall was not refused") and
  about 40 integration tests fail, plus 6 unit tests. None of that is a
  product bug.
- Where an ordinary user may create a user namespace, the runner moves into
  one and uses overlay copies, which do not support "Update from your
  folder"; 9 `cmd/agentbus` integration tests then fail. CI's Ubuntu 24.04
  restricts user namespaces, so to match CI run with `AGENTBUS_USERNS=off`.
- Unset `NODE_OPTIONS` before testing: TestAgentbusIsTheWallsStarter fails
  when the shell exports it.
- TestIsolatedFolderNotInCommitRefused and TestIsolatedSymlinkOutRefused
  fail here as any user at upstream `dc89b20`: a refused git-isolated turn
  leaves an empty `.isolation/` folder in the copies folder.
- `isolation` TestCopyOfACloneHasItsOwnRepo and TestOverlayOfACloneHasItsOwnRepo
  assume `git config init.defaultBranch main`; on a machine defaulting to
  `master` they fail with "unknown revision origin/main".
- The layering tests (`cmd/agentbus/layers_test.go`) read the source tree,
  so run them from the package directory, not from a compiled binary
  elsewhere.

## Where things are

- Control: `api`, `jobs`, `queue` (jobs.db), `store` + `event` (events.db,
  the record), `settings` (settings.db with an outbox), `credentials`.
- Runner: `runner`, `run`, `harness`, `isolation`, `workspace`,
  `connector` (apply), `wall` (srt sandbox), `blobs`.
- Both: `gateway`, `adapter`, `replay`, `redact`, `cost`.
- Runner protocol version is `jobs.ProtocolVersion` (exact match, no range):
  bump it and its history comment for any wire change, and upgrade control
  and runners together.

## Known sharp edges (check before touching these areas)

- Nothing is ever deleted from events.db or jobs.db; turn tokens are pinned
  in `redact.Known` for the life of the process.
- No default cost cap or depth cap on agents asking agents
  (`queue/budget.go`); asked and delegated turns have no time limit.
- `RemoveRunner` refuses a runner seen in the last minute.
- The gateway guard skips compressed replies and calls with no readable
  shell command; string rules can be beaten by shell expansion.
- `isolation/remove.go` creates `<workdir>/.removing` on demand, after the
  wall is built; treat it as attacker-reachable.

The full review, with file:line references, is the "AgentBus: architecture
and staff-engineer review" doc.
