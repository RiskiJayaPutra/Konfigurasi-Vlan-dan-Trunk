# Konfigurasi VLAN dan Trunking

Praktikum Packet Tracer - Configure VLANs and Trunking (Physical Mode)

## 📝 Deskripsi

Proyek ini merupakan implementasi konfigurasi VLAN (Virtual Local Area Network) dan Trunk pada Cisco Switch menggunakan Packet Tracer. VLAN digunakan untuk meningkatkan performa jaringan dengan memisahkan broadcast domain dan meningkatkan keamanan jaringan.

## 🎯 Tujuan Pembelajaran

1. Membangun topologi jaringan dan konfigurasi dasar perangkat
2. Membuat VLAN dan assign port switch ke VLAN
3. Memelihara VLAN port assignments dan VLAN database
4. Mengkonfigurasi 802.1Q trunk antara switch

## 🔧 Topologi Jaringan

**Perangkat yang Digunakan:**

- 2 Switch (S1 dan S2)
- 2 PC (PC-A dan PC-B)

**Tabel Addressing:**

| Device | Interface | IP Address   | Subnet Mask   | Default Gateway |
| ------ | --------- | ------------ | ------------- | --------------- |
| S1     | VLAN 1    | 192.168.1.11 | 255.255.255.0 | N/A             |
| S2     | VLAN 1    | 192.168.1.12 | 255.255.255.0 | N/A             |
| PC-A   | NIC       | 192.168.10.3 | 255.255.255.0 | 192.168.10.1    |
| PC-B   | NIC       | 192.168.10.4 | 255.255.255.0 | 192.168.10.1    |

## 📋 Konfigurasi yang Dilakukan

### Part 1: Konfigurasi Dasar Switch

- Setting hostname (S1 dan S2)
- Konfigurasi password (enable secret, console, vty)
- Enkripsi password dengan `service password-encryption`
- Membuat banner MOTD
- Konfigurasi IP address pada VLAN 1
- Shutdown unused ports untuk keamanan
- Save running-config ke startup-config

### Part 2: Membuat VLAN dan Assignment Port

**VLAN yang Dibuat:**

- **VLAN 10** - Operations (untuk PC-A dan PC-B)
- **VLAN 20** - Parking_Lot
- **VLAN 99** - Management (untuk management switch)
- **VLAN 1000** - Native (untuk native VLAN trunk)

**Port Assignment:**

- S1 F0/6 → VLAN 10 (PC-A)
- S2 F0/18 → VLAN 10 (PC-B)
- S1 & S2 VLAN 99 → Management IP

### Part 3: Maintenance VLAN

- Assignment multiple interfaces ke VLAN
- Remove VLAN assignment dari interface
- Menghapus VLAN dari database
- Best practice: Reassign port sebelum menghapus VLAN

### Part 4: Konfigurasi 802.1Q Trunk

**Konfigurasi Trunk di F0/1 (S1 dan S2):**

- Menggunakan DTP (Dynamic Trunking Protocol) mode dynamic desirable
- Manual trunk configuration dengan `switchport mode trunk`
- Mengubah Native VLAN dari VLAN 1 ke VLAN 1000 untuk keamanan
- Verifikasi trunk dengan `show interfaces trunk`

## 🔑 Perintah-Perintah Penting

### Konfigurasi VLAN

```
S1(config)# vlan 10
S1(config-vlan)# name Operations
```

### Assignment Port ke VLAN

```
S1(config)# interface f0/6
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 10
```

### Konfigurasi Trunk Manual

```
S1(config)# interface f0/1
S1(config-if)# switchport mode trunk
S1(config-if)# switchport trunk native vlan 1000
```

### Verifikasi

```
S1# show vlan brief
S1# show interfaces trunk
S1# show ip interface brief
```

## ✅ Hasil Testing

- ✅ S1 dapat ping S2 setelah trunk dikonfigurasi
- ✅ PC-A dapat ping PC-B (sama-sama di VLAN 10)
- ❌ PC-A tidak dapat ping S1 (beda VLAN: 10 vs 99)
- ❌ PC-B tidak dapat ping S2 (beda VLAN: 10 vs 99)

**Catatan:** Untuk komunikasi antar VLAN diperlukan Layer 3 device (router/layer 3 switch) untuk Inter-VLAN routing.

## 💡 Key Learnings

1. **VLAN Segmentation** - Memisahkan traffic berdasarkan fungsi/departemen
2. **Trunk Links** - Memungkinkan multiple VLAN melewati satu link
3. **Native VLAN Security** - Mengubah Native VLAN dari default (VLAN 1) meningkatkan keamanan
4. **DTP vs Manual Trunk** - Manual trunk lebih reliable untuk interoperability dengan non-Cisco devices

## 🎥 Video Tutorial

Untuk penjelasan lebih detail, tonton video tutorial di:
**[https://youtu.be/uDmkH6sPCXU](https://youtu.be/uDmkH6sPCXU)**

## 📁 File

- `TA_judul_3.pkt` - File Packet Tracer dengan konfigurasi lengkap

## 👤 Author

Riski Jaya Putra

## 📅 Informasi

- **Mata Kuliah:** Praktikum Jaringan Komputer
- **Semester:** 5
- **Topik:** Konfigurasi VLAN dan Trunking

---

⭐ **Note:** Pastikan Cisco Packet Tracer sudah terinstall untuk membuka file .pkt
