# Draft - WIP

| action | install | update/repair | uninstall | remarks
|:-------|:-------:|:-------------:|:---------:|:-------
| Custom: detach --all | | X | | Stubs will not use VBoxUSB after this.
| Custom: disable_forced | | X | | VBoxUSB will not be used after this.
| Custom: unbind --all | | | X | Stops all sharing (forced or not). VBoxUSB will not be used after this.
| Custom: uninstall_stubs | | | X | Cleanup device tree.
| Custom: uninstall_old_drivers | | | X | Cleanup drivers.
| Custom: uninstall_driver | | | X | Cleanup drivers.
| MSI: StopServices | | | | Before VBoxUSBMon can stop, VBoxUSB must not be used.<br/>Schedule actions to accomplish that *before* StopServices.
| ... (including MSI: InstallFiles) | | | | No actions depending on `usbipd` for install, files/registry would not be available.<br/>Schedule any actions *before* InstallServices to ensure they come after all of these.
| Custom: uninstall_stubs | X | X | | Cleanup device tree.
| Custom: install_driver | X | X | | Make (PnP) driver available for future stubs.
| Custom: updated_forced | X | X | | Update driver for forced devices.<br/>Driver will not be loaded, because the device is disabled at this time.<br/>Should be no-op for install.
| Custom: uninstall_old_drivers | X | X | | Cleanup drivers.<br/>Also on install, to clean up after 
| Custom: install_monitor | X | X | | Install VBoxUSBMon service (cannot use InstallService because it is kernel mode).
| MSI: InstallServices | X | X | | Will install `usbipd` service, which depends on VBoxUSBMon.<br/>Schedule custom installation of VBoxUSBMon *before* InstallServices.
| MSI: StartServices | | | | Will start `usbipd`, which depends on VBoxUSBMon, which will therefore also be started.<br/>Schedule actions that require VBoxUSBMon running *after* StartServices.
| Custom: enable_forced | | X | | VBoxUSB will not be used after this.
