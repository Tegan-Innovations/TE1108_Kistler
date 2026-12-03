# TE1108 Kistler Setup Guide

Use this sequence to prepare a replacement IPC or commission the station. Confirm the site-specific inputs before applying settings to the machine.

| Step | Where | Action | Evidence |
| --- | --- | --- | --- |
| 1. Select the release | Engineering PC | Identify the approved source revision and check the drawings and SDS against the station. | [Release records](../releases/README.md), [drawings](../electrical/README.md), [SDS](../software-documentation/README.md) |
| 2. Prepare the engineering PC | Engineering PC | Confirm the required TwinCAT XAE, HMI Engineering and TwinSAFE tool versions. Open the TwinCAT solution with those tools. | [Solution](../../TE1108_Kistler.sln) |
| 3. Prepare the IPC | Machine IPC | Obtain the approved IPC image or runtime installers and licences. Confirm the IPC asset, network plan and ADS target. | Record the image or runtime versions, licence references and target in the release record. |
| 4. Verify the control project | Engineering PC and IPC | Compare the projects and drawings with the installed hardware. Follow the site procedure for PLC and TwinSAFE deployment and acceptance. | Record the target, hardware comparison and safety verification. |
| 5. Verify the maXYmos | Machine IPC and maXYmos | Use the configuration guide with the approved device settings. Compare the live network settings with the archived values before restoration. Verify device communication and I/O using the station acceptance procedure. | [Archived maXYmos network settings](../releases/release-evidence.md#archived-maxymos-network-settings), [configuration guide](Kistler_maXYmos_configurationGuide.pdf), [I/O reference](../software-documentation/in_out_Kistler.pdf) |
| 6. Publish and check the HMI | Engineering PC and IPC | Follow the HMI publication guide with the approved server target and package. | [HMI publication guide](twincat-hmi.md) |
| 7. Complete acceptance | Machine | Record the applicable FAT and site checks and close or assign outstanding items. | [Commissioning checklist](commissioning.md) |

Confirm the IPC image and licenses, installed runtime versions, network addresses and HMI URL, and the approved maXYmos backup and restoration procedure with the station owner.
