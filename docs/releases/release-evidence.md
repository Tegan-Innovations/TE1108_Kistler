# Kistler Release Evidence

This inventory records the available evidence and the fields to confirm before identifying an approved deployment release.

| Field | Evidence or open item |
| --- | --- |
| Project and machine | TE1108 Kistler Station |
| Line | Line 2 is identified on the supplied conformity declaration. Confirm the target deployment line and IPC. |
| Documentation baseline | The source checkout was based on `f5c73725d3d8daa9e3d09be1bb504e687a43114b` on `develop`. |
| Repository tag | `v1.0.0-rc.3` is the latest listed `v1.0.0*` tag on origin. Confirm the source commit or tag for the HMI package. |
| TwinCAT project version | `3.1.4026.22` is recorded in the system project. Confirm the installed engineering, PLC runtime, TwinSAFE and HMI versions on the target. |
| HMI archive supplied | `Kistler_v1.0.0_hmi.zip`, SHA-256 `f0617b6bef5f0fabf6fbd085a5b979db40d2d437050b3f9ca6ed96d1a9decb89`. The archive contains password history and operational logs. Confirm a clean deployment package and its source revision. |
| Design and drawings | [SDS R1](../software-documentation/README.md), [drawing index](../electrical/README.md) |
| FAT | [FAT report R1](EP3R2-TE1108-Kistler-FAT_R1.pdf). Confirm sign-off, date and applicability to the deployed revision. |
| Deployment and ownership | Confirm release date, engineering owners, IPC network settings, HMI endpoint and approved package location. |
