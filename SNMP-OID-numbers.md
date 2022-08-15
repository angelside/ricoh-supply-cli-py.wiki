## How did I got the SNMP OID numbers?

We need the [snmpwalk](https://man.archlinux.org/man/extra/net-snmp/snmpwalk.1.en) tools.

### Install the tools

#### Arch linux

```bash
$> sudo pacman -S net-snmp
```

#### Ubuntu

```bash
$> sudo apt install snmp
```

#### Windows

Use provided binaries from [net-snmp](https://elifulkerson.com/articles/net-snmp-windows-binary-unofficial.php)


### Use the tools

_This will dump all OID data to the text file. IP is the printer IP of course._

```bash
$> snmpwalk -v 1 -c public 172.168.0.5 > printer_172.18.80.47.txt
```

So, when we open the text file we can find printer model for example.
`SNMPv2-SMI::mib-2.43.5.1.1.16.1 = STRING: "IM C3500"`

We can directly query this with below

```bash
$> snmpwalk -v2c -c public 172.168.0.5 SNMPv2-SMI::mib-2.43.5.1.1.16.1
SNMPv2-SMI::mib-2.43.5.1.1.16.1 = STRING: "IM C3500"
```

With [1.3.6.1.2.1.43](https://oidref.com/1.3.6.1.2.1.43), 1.3.6.1.2.1.43 is a fixed identifier.

```bash
$> snmpwalk -v2c -c public 172.168.0.5 1.3.6.1.2.1.43.5.1.1.16.1
SNMPv2-SMI::mib-2.43.5.1.1.16.1 = STRING: "IM C3500"
```
