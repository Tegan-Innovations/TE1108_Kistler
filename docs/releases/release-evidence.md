# Kistler Release Evidence

This inventory records the available evidence and the fields to confirm before identifying an approved deployment release.

| Field | Evidence or open item |
| --- | --- |
| Project and machine | TE1108 Kistler Station |
| Line | Line 2 is identified on the supplied conformity declaration. Confirm the target deployment line and IPC. |
| Documentation baseline | The source checkout was based on `f5c73725d3d8daa9e3d09be1bb504e687a43114b` on `develop`. |
| Source release | [v1.0.0](v1.0.0.md) records the reported validation, failed integrated build and successful standalone HMI build. The matching runtime package and signed FAT remain unverified. |
| Candidate tag | [v1.0.0-rc.4](v1.0.0-rc.4.md) points to `d1d4ea4d6246b691f8761ee7ef06e3038492fd78`. The tag includes the functional change from 2026-10-12 (`f5c7372`) and the application name correction (`7e29815`). Confirm the approved source revision and TwinCAT HMI deployment package for the target IPC. |
| TwinCAT project version | `3.1.4026.22` is recorded in the system project. Confirm the installed engineering, PLC runtime, TwinSAFE and HMI versions on the target. |
| maXYmos settings backup | `Kistler_v1.0.0_hmi.zip`, SHA-256 `f0617b6bef5f0fabf6fbd085a5b979db40d2d437050b3f9ca6ed96d1a9decb89`. The archive contains password history and operational logs and is kept outside Git. Confirm its approved storage location and applicability to the target device. |
| Design and drawings | [SDS R1](../software-documentation/README.md), [drawing index](../electrical/README.md) |
| FAT | [FAT report R1](EP3R2-TE1108-Kistler-FAT_R1.pdf). Signed FAT pending. Record the sign-off date and applicable deployed revision when the signed copy is available. |
| Reported machine IPC configuration | Ethernet `192.168.0.11/24` (mask `255.255.255.0`). EtherCAT adapter uses DHCP with reported mask `255.255.0.0` (/16). TwinCAT Standard `4026.22.0` and TwinCAT HMI Server `14.13.0`. The HMI is published on port `1020`. Confirm the active ADS endpoint and applicability to each tag. |
| Deployment and ownership | Confirm release date, engineering owners and approved package location. |

## Archived maXYmos Network Settings

The supplied backup records these values. Confirm the active configuration on the target equipment before use.

| Interface | IPv4 address | Subnet mask | Gateway | Backup entry |
| --- | --- | --- | --- | --- |
| Primary Ethernet (`eth0`) | `192.168.0.100` | `255.255.255.0` | `192.168.0.122` | `interfaces` and `setupGlobal.xml` |
| USB client (`usb0`) | `192.168.240.1` | `255.255.255.0` | | `interfaces` and `setupGlobal.xml` |
| Fieldbus | `192.168.61.252` | `255.255.255.0` | `192.168.61.1` | `setupGlobal.xml` |
