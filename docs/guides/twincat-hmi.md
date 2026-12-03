# TwinCAT HMI Installation and Publication

1. Select the approved source revision and confirm the HMI Engineering and Server versions for the target IPC.
2. Open [Kistler_HMI](../../Kistler_HMI/Kistler_HMI.hmiproj) and verify the publish target, server endpoint and ADS configuration against the station setup.
3. Use the approved deployment package or publish procedure for that IPC. Record the package filename, version and SHA-256 in the release record.
4. Open the station HMI and verify live PLC status, command behavior, alarms and access with the corresponding roles. Record results in the commissioning checklist.

The maXYmos settings backup is tracked in the [release evidence](../releases/release-evidence.md). Obtain the approved TwinCAT HMI deployment package or publish procedure for the target IPC.
