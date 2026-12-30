# Security

**Reporting:** use "Report a vulnerability" on this repository's Security tab. That stays private
until there is a fix. Please do not open a public issue.

**Supported:** the latest tag and `main`. Blood itself is pre-alpha (`0.0.x`), so fixes are not
carried back to older versions.

**Not a vulnerability here,** since the README describes it:

- An internal address that the `is_*` checks do not flag. They follow the classes of the RFCs, as Go's
  do, and are not a list to block. Allow the networks you know instead.
- `Prefix.contains` answering false for an address with a zone, or for an IPv4-mapped one in an IPv4
  prefix.
