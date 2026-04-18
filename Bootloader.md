Interact with the Gecko bootloader in the adapter.

The bootloader can be entered from the following firmware (if not using dedicated button):
- EmberZNet NCP (a.k.a. zigbee_ncp, ncp-uart-hw, EZSP NCP)
- OpenThread RCP (a.k.a. openthread_rcp, ot-rcp)
- Multiprotocol RCP (a.k.a. rcp-uart-802154)

> [!TIP]
> If your adapter refuses to enter the bootloader when using this command, you may need to use the dedicated button (if any) to force it. The 'Force Reset' option (prompt only available for supported adapters) can also force the adapter to enter the bootloader.

## Get info

Print the Gecko Bootloader information.

Example:

```
Gecko Bootloader v1.12.00.
```

## Update firmware

Update the adapter's firmware. Both upgrade and downgrade are supported.

You will be asked to provide a GBL update file when entering this menu. This may be from the pre-defined list (based on the adapter model you previously selected), a URL, or a file in the data folder.

> [!TIP]
> You can also upgrade the bootloader itself with this menu, if you have a proper GBL file for it.

## Clear NVM3

Clear the entire NVM3 of the adapter.

See https://github.com/Nerivec/silabs-firmware-recovery?tab=readme-ov-file#nvm3-clear for more details.

> [!CAUTION] 
> Read the above link first! This will erase any network (and associated configuration) present in the adapter. It is recommended you [do a backup](https://github.com/Nerivec/ember-zli/wiki/Stack#backup-network) first (or ensure you have one from Zigbee2MQTT), clear the NVM3, then [restore your backup](https://github.com/Nerivec/ember-zli/wiki/Stack#restore-network) (Zigbee2MQTT will do that automatically on start if needed).

> [!TIP]
> It is recommended to clear NVM3 when changing firmware type (e.g. going from NCP to Router), or when changing firmware source (e.g. going from the manufacturer firmware, to a custom build).

> [!TIP]
> This can also be used to clear any data before resale of hardware, or even just to cleanup before creating a brand new network.

## Clear APP

Clear the entire APP of the adapter. This effectively erases the entire firmware. _Should only be used to try to recover bricked adapters._

See https://github.com/Nerivec/silabs-firmware-recovery?tab=readme-ov-file#app-clear for more details.

> [!CAUTION] 
> Read the above link first! This will erase any network (and associated configuration) present in the adapter. It will take a lot longer than flashing a regular firmware, make sure you have a stable connection before starting.

> [!IMPORTANT]
> You MUST flash a new firmware afterwards. The adapter will remain in bootloader until you do.

## Exit bootloader

Exit the bootloader and let the EmberZNet stack run.
