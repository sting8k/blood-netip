# blood_netip

[![BloodPkg](https://bloodpkg.org/badge/sting8k/blood-netip.svg)](https://bloodpkg.org/pkg/sting8k/blood-netip/)

IP addresses, address and port pairs, and CIDR prefixes for [Blood](https://github.com/anomalyco/blood),
with the strict parsing and the rules of Go's `net/netip`.

- `Addr`: IPv4, or IPv6 with an optional zone (`fe80::1%en0`)
- `AddrPort`: `192.0.2.1:80`, `[2001:db8::1]:80`
- `Prefix`: `10.0.0.0/8`, `2001:db8::/32`

All three are `Copy`, compare with `==` and `<`, sort, and work as `Map` keys. Parsing and
calculating with them never uses the heap. The package needs no capabilities and no FFI, and
builds on `std.sys.Ipv4Addr` and `std.sys.Ipv6Addr`, so an address goes to `std.sys.Net`
without being parsed again.

## Install

```sh
blood pkg add github:sting8k/blood-netip@v0.2.0 --name blood_netip
```

## Use

```blood
namespace demo

/// Where to connect for `target`, such as `10.1.2.3:443`, or `.None` when it is outside `net`.
pub fn inside(net: blood_netip.Prefix, target: str) -> Option<blood_netip.AddrPort> fails { Malformed } {
    let to = blood_netip.AddrPort.parse(target)?
    let addr = to.addr.with_zone(blood_netip.Zone.NONE).unmap()
    if net.contains(addr) { .Some(blood_netip.AddrPort { addr, port: to.port }) } else { .None }
}

test "only the network itself is inside, however it is written" {
    let net = blood_netip.Prefix.parse("10.0.0.0/8")?
    assert inside(net, "[::ffff:10.1.2.3]:443")? == .Some(blood_netip.AddrPort.parse("10.1.2.3:443")?)
    assert inside(net, "192.0.2.1:443")? is .None
}
```

- **Parse:** `T.parse(str)` and `T.parse_bytes([u8])` fail `std.Malformed` with the offset of the
  bad byte.
- **Print:** `.text()`, or `"$a"` in a string. IPv6 comes out as RFC 5952 says.
- **Look inside an address:** `match` on `.V4(v4)` and `.V6 { ip, zone }`, which hold the
  `std.sys` types.
- **`std.sys.SocketAddr`:** `AddrPort.from_socket_addr(sa)` and `p.to_socket_addr()?`.
- **Networks:** `Prefix.new(addr, bits)?` keeps the host bits, and `addr.prefix(bits)?` or
  `.masked()` clears them.

`blood map --sig 'blood_netip.*'` lists everything.

## Before you use this as a guard

Allow the networks you know, as `inside` does, and connect to the address you checked, not to the
text it came from.

**The `is_*` checks are not a list of internal addresses.** They follow the classes of the RFCs, as
Go's do. `is_global_unicast` is true for private addresses, and also for these ranges, which no
other check finds:

- `0.0.0.0/8` except `0.0.0.0`, `100.64.0.0/10` (carrier NAT), `192.0.0.0/24`, `198.18.0.0/15`,
  `240.0.0.0/4` except the broadcast address, and `fec0::/10`
- IPv6 that carries an IPv4 address, which a gateway may turn into `10.0.0.1` again:
  `64:ff9b::/96` and `64:ff9b:1::/48` (NAT64), `2002::/16` (6to4), `2001::/32` (Teredo),
  `::ffff:0:0:0/96`, and `::/96` except `::` and `::1`. `unmap` only undoes `::ffff:0:0/96`.

First call `.with_zone(Zone.NONE).unmap()`, because these look at the whole address:

- `is_unspecified` is true only for exactly `0.0.0.0` and `::`. It is false for `::%eth0` and
  `::ffff:0.0.0.0`, and `is_global_unicast` is then true for `::%eth0`.
- `Prefix.contains` is false for any address with a zone, and an IPv4 prefix does not contain
  `::ffff:10.0.0.1`.

The other `is_*` checks ignore the zone, and all but `is_interface_local_multicast` see through
an IPv4-mapped address. Go has the same rules.

Write IPv4 networks as IPv4: `::ffff:10.0.0.0/8` is the network `::/8`, which contains `::1` and
every IPv4-mapped address.

## Zones and `std.sys`

`std.sys.SocketAddr` holds a zone as a number, `scope_id`, and `std.sys.IpAddr` has no zone.

- `to_socket_addr` turns `%4` into `scope_id` 4. It fails `Error.NoScopeId` for a name such as
  `%en0`, which only the host can look up, and for `%0` and `%04`, which would not come back as
  they were written.
- `to_ip_without_zone` drops the zone, as its name says. `Prefix.new` and `Addr.prefix` drop it
  too, as in Go: a prefix never has one.

## Performance

Median time per call on arm64, `blood` 0.0.26 `--release` against Go 1.27.5, same inputs:

| | blood_netip | Go `net/netip` |
|---|---|---|
| Parse IPv4 | 20 ns | 27 ns |
| Parse IPv6 | 27 ns | 107 ns |
| Parse IPv4 CIDR | 14 ns | 37 ns |
| Parse IPv6 CIDR | 24 ns | 75 ns |
| `Prefix.contains`, IPv4 / IPv6 | 1.5 / 2.0 ns | 3.5 / 4.4 ns |

Addresses are parsed by `std.sys`, so the parse rows measure both together.

## Differences from Go's `net/netip`

- There is no zero, invalid `Addr`, `AddrPort` or `Prefix`. `next` and `prev` return `.None` at
  the ends of the range, and a prefix length that is too long fails `Error.PrefixTooLong`.
- A zone is at most 16 printable ASCII characters other than space, `%`, `[`, `]`, `/` and `:`; Go
  takes any bytes, so `[::1%x]:80]:80` and line breaks pass there. The usual names on Linux and
  macOS fit. Refused are Windows names that are long or have a space (`Ethernet 2`), and Linux names
  someone gave a `%`, a bracket or a letter outside ASCII. The number always works: `%12`.
- A port with a leading zero (`1.2.3.4:080`) is refused, as `std.sys.SocketAddr` does.
- Left out: the binary and text marshalling methods, `StringExpanded`, and the constructors from
  bytes, for which `std.sys.Ipv4Addr.from_octets` and `Ipv6Addr.from_octets` serve.
