## UXN Devices
An UXN device is one which can be attached directly to an UXN computer using device cables. At the minimum your BlockEntity must implement the `api.devices.IAttachableDevice` interface. For convenience extend the `api.devices.GenericDeviceBlock` and `api.devices.GenericDeviceBlockEntity` classes. These also include the `GenericDeviceScreen` which allows the user to right click your block entity and adjust its device number.

### File Devices
Varvara spec expects the File devices mounted at 0xa and 0xb to have access to the same filesystem. To support this, there is a special mechanism for registering filesystem providing devices. (TODO once finalized)

## Serial Peers
A serial peer is a block which can be connected to another serial peer, allowing for a bidirectional serial data stream. The only thing required for you to add one is to implement the `api.serial.ISerialPeer` interface on your BlockEntity. For convenience extend the `api.serial.SerialPeerBlock` and `api.serial.SerialPeerBlockEntity` respectively.