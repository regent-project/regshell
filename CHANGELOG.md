# Release v0.3.0

## What's Changed

### Breaking: standard terminology

- Updated to regent-sdk v0.27.0 (from v0.14.0), which renames its types to
  the vocabulary of Kubernetes, PowerShell DSC, Ansible and Puppet: module
  invocations now build a *desired state* (was expected state) and **apply**
  it (was reach/enforce); the generated YAML uses `Become: !Sudo` (was
  `Privilege: !WithSudo`).

### Fixes

- The `timeout` parameter is now written as a duration (`timeout=60` gives
  `60s`; `2m` is also accepted), as current regent-sdk versions expect. Without
  this, every module invocation failed to parse.
