OT
===
🔙 [MENU README](../README.md#note)


# OT
```
SCADA <--Modbus--> Controller  <====> 現場 on site
(量、測、調、控) (Measurement, Adjustment, Control)   (RTU、DCS、PLC)    (機台、設備、設施) (Machines, equipment, facilities)

量(Read)調(Write) : 類比訊號 Read/Write: Analog signal
測控              : 非類比訊號 Measurement and Control: Non-Analog Signal
```

# tcpdump
```bash
# 在 Modbus 通信中，通常是使用 TCP 協定的 502 Port
# In Modbus communication, the TCP protocol's 502 port is typically used.
tcpdump tcp port 502 -vv -w modbus.cap
tcpdump -i ens3 port 502 -A -w OT_Dump.pcap
```



# Analyze
Setting
```
1. Transmission Control Protocol
2. "Right Click"
3. Protocal Preference
4. "Cancel"  Aynalze TCP sequence numbers
```
網卡型號和MAC地址
Network card model and MAC address
```
1. View
2. Name Resolution
3. "Enable" Resolve Network Address
```
Statstic
```
1. Endpoints : 網卡、IP數量 Network card, number of IP addresses
2. Conversation
3. Protocol Hierachy
```
Transaction Idntifier Filiter
```bash
mbtcp.trans_id=247
```

# Modbus
Modbus/TCP
```
1. Transaction Identifier：佔2個Byte，用於標示通訊的識別碼 It occupies 2 bytes and is used to identify the communication identifier.
2. Protocol Identifier   ：佔2個Byte，用於表示 Modbus 協定的版本 It occupies 2 bytes and is used to represent the version of the Modbus protocol.
3. Length                ：佔2個Byte，表示後續資料的長度 It occupies 2 bytes, indicating the length of subsequent data.
4. Unit Identifier       ：佔1個Byte，用於識別 Modbus 設備或單元 Occupying 1 byte, used to identify Modbus devices or units.
```
Modbus
```
1. Function Code：佔1個Byte，表示 Modbus 操作的類型。It occupies 1 byte and represents the type of Modbus operation.
                  功能碼用於區分讀數據、寫數據、診斷等不同的 Modbus 操作 Function codes are used to distinguish between different Modbus operations such as reading data, writing data, and diagnostics.
                  function多少出去就多少回來，如果不一致基本上就是error code The function should return exactly what it sends out; otherwise, it will likely return an error code.
2. Data Field   ：(Click Function Code)這個字段的長度可變，根據Modbus操作的不同而異 The length of this field is variable, depending on the Modbus operation.
                  它包含了具體的數據，例如讀取或寫入的數據 It contains specific data, such as data read or written.
```


# ModbusAnalog
> Try to Analyze modbusAnalog
> And Try to answaer question in ModbusAnalogAns.txt
