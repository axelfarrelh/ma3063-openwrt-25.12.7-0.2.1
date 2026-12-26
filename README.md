# OpenWrt 25.12.7 untuk Ruijie RG-MA3063 (FIT `config@mp02.1`)

Port tidak resmi OpenWrt 25.12.7 untuk router **Ruijie RG-MA3063** (AX3000, umumnya versi China Mobile). Device ditambahkan ke target upstream `qualcommax/ipq50xx` (kernel 6.12). SoC IPQ5018 sudah didukung resmi sejak 25.12, jadi isi port ini hanya definisi board MA3063, dengan basis CMCC PZ-L8 yang hardware-nya hampir sama.

> [!IMPORTANT]
> **Repo ini khusus untuk unit yang U-Boot-nya mencari FIT config `config@mp02.1`.**
> Image di sini hanya membawa satu konfigurasi FIT, yaitu `config@mp02.1`. Kalau U-Boot unit Anda mencari nama lain (misalnya `config@mp03.5-c1`), image ini **tidak akan boot**. Untuk varian `config@mp03.5-c1`, gunakan repo [ma3063-openwrt-25.12.7](https://github.com/axelfarrelh/ma3063-openwrt-25.12.7). Cara mengeceknya ada di [Langkah 0](#langkah-0--pastikan-u-boot-memakai-configmp021).

> [!WARNING]
> Ini firmware tidak resmi dan belum masuk upstream OpenWrt. Flashing lewat UART selalu punya risiko bata. Simpan **backup MTD lengkap** sebelum mulai dan gunakan dengan risiko sendiri.

## Daftar isi

- [Spesifikasi](#spesifikasi)
- [Isi repo](#isi-repo)
- [Fitur dan perbedaan dengan port komunitas](#fitur-dan-perbedaan-dengan-port-komunitas)
- [Peta port Ethernet](#peta-port-ethernet)
- [Build](#build)
- [Instalasi](#instalasi-butuh-ttl-115200-8n1)
- [Upgrade dan kembali ke stock](#upgrade-berikutnya)
- [Catatan RAM 256 MB](#catatan-ram-256-mb)
- [Risiko yang sudah diketahui](#risiko-yang-sudah-diketahui)
- [Lisensi](#lisensi)
- [Kredit](#kredit)

## Spesifikasi

| | |
|---|---|
| SoC | Qualcomm IPQ5018 (board AP-MP02.1), 2x Cortex-A53 |
| RAM | 256 MB DDR3 |
| Flash | 128 MB SPI-NAND (Winbond / Macronix / FudanMicro FM25S01A) |
| Ethernet | 4x 1 GbE: 1 WAN (GE PHY internal IPQ5018) + 3 LAN (switch QCA8337 via SGMII) |
| WiFi 2.4 GHz | IPQ5018, 2x2 802.11ax |
| WiFi 5 GHz | QCN6102, 2x2 802.11ax (memakai firmware keluarga QCN6122) |
| LED | Status hijau / biru / merah |
| Tombol | Reset, WPS |
| UART | 115200 8N1 |
| FIT config | `config@mp02.1` |

## Isi repo

| File | Fungsi |
|---|---|
| `patches/0001-qualcommax-ipq50xx-add-support-for-Ruijie-RG-MA3063.patch` | Satu commit di atas tag `v25.12.7`: DTS, definisi image, BDF WiFi, MAC, sysupgrade A/B, `fw_env.config` |
| `patches-mac80211/990-ath11k-shrink-dp-rings-for
