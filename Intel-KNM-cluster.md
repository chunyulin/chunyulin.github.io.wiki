# Services
- knm8: frontier-squid


# Spec
* 144 nodes (Accepted on 2018.06)
  - Altos W2000h-W570hF4 (WN)
  - Altos R360 F4 (CE+Mgm)
  - (Intel Omni-Path Director Class Switches 100 Series)
  - 10GbE Switch (Arista 7050SX)
  - DDN StrorageScaler 8462 + (DDN StrorageScaler 8462 (84 drive)+DDN EF4024)
* Electricity ~ 400 kWh/yr, 2 Mil MO. Maintainence fee ~ 1.4 Mil (17 Mil * 8%). 
* CPU: Xeon Phi 7295 (72-core*4 @ 1.5GHz, TDP 320W)
* Storage: 3D-Xpoint/ Luster
* Networking: OmniPath, 140.110.9.121~128/24

## Node layout:
- knm[1-8]:    192.168.1.[1-8]
- mds[01-02]:  192.168.1.20[1-2]
- oss[01-02]:  192.168.1.20[3-4] Each has a 94TB block space (42x 5.5TB HDD)
- c[017-160]:  192.168.1.[017-160]   9-group * 16 nodes
- BMC sement: 192.168.4.*