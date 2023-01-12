# Layer 2
[0x0000] Start(LSB): 0x05
[0x0001] Start(MSB): 0x64
[0x0002] Len: 5~255 --> Essential: Ctrl(1B), Dst(2B), Src(2B)/Optional: User Data(0~250B)
[0x0003] Ctrl
[0x0004] Dst(LSB)
[0x0005] Dst(MSB)
[0x0006] Src(LSB)
[0x0007] Src(MSB)
[0x0008] CRC-Header(LSB)
[0x0009] CRC-Header(MSB)
[0x000A~0x0019] User Data 0(16 Bytes)
[0x0020~0x001B] CRC-User 0(2 Bytes)