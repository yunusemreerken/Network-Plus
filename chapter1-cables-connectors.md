# Chapter 1 - Cables & Connectors / Kablolar ve Konnektörler

---

## 🇬🇧 English

<details>
<summary>Why Do We Learn Cables?</summary>

The Network+ exam tests both physical and logical layers. OSI Layer 1 (Physical Layer) is all about cables. Data travels via TCP/IP but physically passes through a cable or fiber. You can't fully understand one without the other.

In real life:
- Which cable goes into which switch in the server room?
- Is there a speed issue — is Cat5e or Cat6 being used?
- Fiber is cut — is it Single-mode or Multi-mode?

</details>

<details>
<summary>568A and 568B Standard</summary>

Pin order in Cat cables is defined by two standards:

| Pin | 568A | 568B |
|-----|------|------|
| 1 | Green-White | Orange-White |
| 2 | Green | Orange |
| 3 | Orange-White | Green-White |
| 4 | Blue | Blue |
| 5 | Blue-White | Blue-White |
| 6 | Orange | Green |
| 7 | Brown-White | Brown-White |
| 8 | Brown | Brown |

The only difference is that the orange and green pairs swap positions.

**Straight-through:** Both ends use the same standard (568B—568B). Connects different device types. PC ↔ Switch, Switch ↔ Router.

**Crossover:** One end is 568A, the other is 568B. Connects same device types. PC ↔ PC, Switch ↔ Switch, PC ↔ Router.

**Auto-MDI/MDIX:** Modern devices detect cable type automatically. For exam purposes, crossover/straight distinction matters when dealing with legacy devices.

</details>

<details>
<summary>Cat Cable Categories</summary>

| Category | Speed | Distance | Note |
|----------|-------|----------|------|
| Cat3 | 10 Mbps | — | Old phone lines |
| Cat5 | 100 Mbps | 100m | Legacy networks |
| Cat5e | 1 Gbps | 100m | Reduced crosstalk |
| Cat6 | 1 Gbps / 10 Gbps | 100m / 55m | |
| Cat6a | 10 Gbps | 100m | |
| Cat7 | 10 Gbps | 100m | Fully shielded |
| Cat8 | 25-40 Gbps | 30m | Data centers |

As the category number increases, so does twist density, shielding, and conductor quality.

**Cable structure:**
- **UTP** → Unshielded
- **STP** → Shielded
- **SFTP** → Fully shielded

The weakest link determines speed. Cat8 cable + Fast Ethernet switch = 100 Mbps.

</details>

<details>
<summary>Fiber Cable Types</summary>

| Type | Distance | Light Source | Usage |
|------|----------|--------------|-------|
| Multi-mode (MMF) | Short | LED | Within data centers |
| Single-mode (SMF) | Kilometers | Laser | Inter-city, ISP |

**Fiber Connectors:**

| Connector | Feature |
|-----------|---------|
| LC | Small, modern, most common, data centers |
| SC | Square, older, ISP lines |
| ST | Round, bayonet-style, older buildings |
| MPO/MTP | Multiple fibers combined, high density |

An SFP module is used to connect fiber cables to ports. The cable doesn't plug in directly — the module goes in first.

</details>

<details>
<summary>Coaxial Cable</summary>

| Type | Usage |
|------|-------|
| RG-6 | Home antenna, satellite, cable TV, internet |
| RG-59 | Older cable TV, short distance |
| RG-58 | Legacy networks (10Base2) |

**Connectors:**
- **BNC** → Legacy network cables, security cameras
- **F-Type** → Home antenna, satellite, cable TV (the screw-in wall port)

The satellite cable in your home is RG-6 with an F-Type connector. No longer used in modern networks but appears on the exam as a legacy infrastructure question.

</details>

<details>
<summary>Other Cable Types</summary>

| Cable | Usage |
|-------|-------|
| Serial | WAN connection between routers, legacy |
| Console / Rollover | Cisco device management, RJ45 → USB |
| USB | Modern device management |
| Thunderbolt | High-speed data transfer, Apple |

</details>

<details>
<summary>Connector Types</summary>

| Connector | Usage |
|-----------|-------|
| RJ11 | 2 pairs, telephone line |
| RJ45 | 4 pairs, ethernet, most common |
| RJ48c | Similar to RJ45, T1 WAN line |
| DB9 (RS-232) | Legacy serial port, console connection |
| DB25 | Legacy parallel port, printer |
| USB-A/B/C | Modern device connections |

</details>

<details>
<summary>Switch, Router, Access Point Differences</summary>

| Device | OSI Layer | Address | Role |
|--------|-----------|---------|------|
| Switch | Layer 2 | MAC | Communication within the same network |
| Router | Layer 3 | IP | Connection between different networks |
| Access Point | Layer 2 | MAC | Connects wireless devices to the network |

**The home modem/router is actually 4 devices in one:**
1. Modem (converts ISP signal)
2. Router (routing between networks)
3. Switch (wired ports)
4. Access Point (WiFi)

**NAT (Network Address Translation):** The router presents multiple internal devices with different local IPs to the outside world as a single IP. Similar to reverse proxy in Nginx — traffic comes to the router, and it forwards it to the correct device.

</details>

---

## 🇹🇷 Türkçe

<details>
<summary>Neden Kablo Öğreniyoruz?</summary>

Network+ sınavı hem fiziksel hem mantıksal katmanı test eder. OSI modelinin 1. katmanı (Physical Layer) kablolardan oluşur. Veriler TCP/IP ile taşınır ama fiziksel olarak bir kablo ya da fiber üzerinden geçer. Birini bilmeden diğeri havada kalır.

Gerçek hayatta:
- Sunucu odasında hangi kabloyu hangi switch'e takacaksın?
- Hız sorunu var, Cat5e mi Cat6 mı kullanılmış?
- Fiber koptu, Single-mode mu Multi-mode mu?

</details>

<details>
<summary>568A ve 568B Standardı</summary>

Cat kablolarda pin sıralaması iki standartta tanımlanmıştır:

| Pin | 568A | 568B |
|-----|------|------|
| 1 | Yeşil-Beyaz | Turuncu-Beyaz |
| 2 | Yeşil | Turuncu |
| 3 | Turuncu-Beyaz | Yeşil-Beyaz |
| 4 | Mavi | Mavi |
| 5 | Mavi-Beyaz | Mavi-Beyaz |
| 6 | Turuncu | Yeşil |
| 7 | Kahverengi-Beyaz | Kahverengi-Beyaz |
| 8 | Kahverengi | Kahverengi |

Fark yalnızca turuncu ve yeşil çiftlerinin yer değiştirmesidir.

**Düz Kablo (Straight-through):** Her iki ucu aynı standart (568B—568B). Farklı cihazları bağlar. PC ↔ Switch, Switch ↔ Router.

**Crossover Kablo:** Bir ucu 568A, diğeri 568B. Aynı tür cihazları bağlar. PC ↔ PC, Switch ↔ Switch, PC ↔ Router.

**Auto-MDI/MDIX:** Modern cihazlar kablo tipini otomatik algılar. Sınavda eski cihaz söz konusuysa crossover/straight ayrımı kritiktir.

</details>

<details>
<summary>Cat Kablo Kategorileri</summary>

| Kategori | Hız | Mesafe | Not |
|----------|-----|--------|-----|
| Cat3 | 10 Mbps | — | Eski telefon hatları |
| Cat5 | 100 Mbps | 100m | Eski ağlar |
| Cat5e | 1 Gbps | 100m | Crosstalk azaltıldı |
| Cat6 | 1 Gbps / 10 Gbps | 100m / 55m | |
| Cat6a | 10 Gbps | 100m | |
| Cat7 | 10 Gbps | 100m | Tam zırhlı |
| Cat8 | 25-40 Gbps | 30m | Veri merkezi |

Kablo numarası arttıkça büküm sıklığı, zırhlama ve iletken kalitesi de artar.

**Kablo yapısı:**
- **UTP** → Zırhsız
- **STP** → Zırhlı
- **SFTP** → Tam zırhlı

Zincirin en zayıf halkası hızı belirler. Cat8 kablo + Fast Ethernet switch = 100 Mbps.

</details>

<details>
<summary>Fiber Kablo Tipleri</summary>

| Tip | Mesafe | Işık Kaynağı | Kullanım |
|-----|--------|--------------|---------|
| Multi-mode (MMF) | Kısa | LED | Veri merkezi içi |
| Single-mode (SMF) | Km'lerce | Lazer | Şehirler arası, ISP |

**Fiber Konnektörler:**

| Konnektör | Özellik |
|-----------|---------|
| LC | Küçük, modern, en yaygın, veri merkezi |
| SC | Kare, eski, ISP hatları |
| ST | Yuvarlak, vidalı, eski binalar |
| MPO/MTP | Çok fiber bir arada, yüksek yoğunluk |

Fiber portlara bağlanmak için SFP modül kullanılır. Kablo direkt girmez, önce modül takılır.

</details>

<details>
<summary>Coaxial Kablo</summary>

| Tip | Kullanım |
|-----|---------|
| RG-6 | Ev anteni, uydu, kablo TV, internet |
| RG-59 | Eski kablo TV, kısa mesafe |
| RG-58 | Eski ağlar (10Base2) |

**Konnektörler:**
- **BNC** → Eski ağ kabloları, güvenlik kameraları
- **F-Type** → Ev anteni, uydu, kablo TV (duvardaki vidalı giriş)

Evdeki uydu kablosu RG-6'dır, ucu F-Type konnektördür. Artık ağlarda kullanılmaz ama sınavda eski altyapı sorusu olarak çıkar.

</details>

<details>
<summary>Diğer Kablo Tipleri</summary>

| Kablo | Kullanım |
|-------|---------|
| Serial | Router'lar arası WAN bağlantısı, eski |
| Console / Rollover | Cisco cihaz yönetimi, RJ45 → USB |
| USB | Modern cihaz yönetimi |
| Thunderbolt | Yüksek hızlı veri transferi, Apple |

</details>

<details>
<summary>Konnektör Tipleri</summary>

| Konnektör | Kullanım |
|-----------|---------|
| RJ11 | 2 çift, telefon hattı |
| RJ45 | 4 çift, ethernet, en yaygın |
| RJ48c | RJ45'e benzer, T1 WAN hattı |
| DB9 (RS-232) | Eski seri port, console bağlantısı |
| DB25 | Eski paralel port, yazıcı |
| USB-A/B/C | Modern cihaz bağlantısı |

</details>

<details>
<summary>Switch, Router, Access Point Farkları</summary>

| Cihaz | OSI Katmanı | Adres | Görev |
|-------|------------|-------|-------|
| Switch | Katman 2 | MAC | Aynı ağ içi haberleşme |
| Router | Katman 3 | IP | Farklı ağlar arası bağlantı |
| Access Point | Katman 2 | MAC | Kablosuz cihazları ağa bağlar |

**Evdeki combo modem aslında 4 cihaz:**
1. Modem (ISS sinyalini çevirir)
2. Router (ağlar arası yönlendirme)
3. Switch (kablolu portlar)
4. Access Point (WiFi)

**NAT (Network Address Translation):** Router, iç ağdaki cihazların farklı yerel IP'lerini dış dünyada tek bir IP olarak gösterir. Nginx'teki reverse proxy mantığına benzer — trafik router'a gelir, o da doğru cihaza iletir.

</details>
