# OSINT Observation — zonetransfer.me

## 1. Target
- Domain: `zonetransfer.me`
- Alasan pemilihan: domain pelatihan yang secara eksplisit mengaktifkan DNS Zone Transfer untuk demonstrasi risiko misconfiguration.

## 2. Metode yang Digunakan
- Whois
- DNS lookup (`dig`)
- DNS Zone Transfer (`dig axfr`)
- Reverse DNS (`dig -x`)
- Whois netblock (ARIN)
- Certificate Transparency (`crt.sh`) — berhasil setelah retry

## 3. Temuan

### 3.1 Whois
- Registrar: Mesh Digital Limited (IANA ID 1390)
- Creation Date: 2011-12-27
- Registry Expiry: 2028-12-27
- Name Server: `nsztm1.digi.ninja`, `nsztm2.digi.ninja`
- Domain Status: `clientDeleteProhibited`, `clientRenewProhibited`, `clientTransferProhibited`, `clientUpdateProhibited`
- Registrant: REDACTED, Organization `Domains By Proxy, LLC` (Whois privacy)
- DNSSEC: unsigned
- Abuse Contact: `abuse@domainbox.com`

### 3.2 Zone Transfer (AXFR)
- Perintah: `dig axfr @nsztm1.digi.ninja zonetransfer.me`
- Hasil: berhasil, 53 record bocor

| Kategori | Contoh Record | Keterangan |
|---|---|---|
| Host internal | `dc-office`, `internal`, `intns1`, `intns2`, `vpn`, `owa`, `office`, `canberra-office` | Dalam skenario nyata, ini adalah kebocoran infrastruktur |
| Kontak | TXT `contact` (Pippa, telepon, email), TXT `Info` (robin@digi.ninja), RP, TXT `robinwood` | Kebocoran informasi kontak |
| Payload contoh | `sqli` TXT `' or 1=1 --`, `xss` TXT `'><script>...`, `sshock` TXT, `cmdexec` TXT `; ls` | Sengaja ditempatkan untuk pengajaran |
| Kesalahan konfigurasi | `staging` CNAME ke `www.sydneyoperahouse.com`, `testing` CNAME loop | Menunjukkan risiko misconfiguration |
| Layanan | SRV `_sip._tcp`, NAPTR `sip`, NAPTR `email` | Teknologi yang digunakan |
| Sertifikat | CERT PKIX | Dapat didekode dengan `openssl` |
| Lokasi | LOC `53 20 56.558 N 1 38 33.526 W` | Koordinat geografis |

### 3.3 Verifikasi A Record
| Host | A Record |
|---|---|
| `office.zonetransfer.me` | `4.23.39.254` |
| `vpn.zonetransfer.me` | `174.36.59.154` |
| `owa.zonetransfer.me` | `207.46.197.32` |

Hasil cocok dengan record AXFR — record masih aktif di DNS.

### 3.4 Atribusi Netblock
| IP | Netblock | Organization | Keterangan |
|---|---|---|---|
| `4.23.39.254` | `4.0.0.0/9` | Level 3 Parent, LLC | `office.zonetransfer.me` |
| `174.36.59.154` | `174.36.0.0/15` | IBM Cloud (sebelumnya SoftLayer) | `vpn.zonetransfer.me` |
| `207.46.197.32` | `207.46.0.0/16` | Microsoft Corporation | `owa.zonetransfer.me` |

Reverse DNS untuk `4.23.39.254` kosong (tidak ada PTR record).

### 3.5 Certificate Transparency (crt.sh) — Percobaan Pertama
- Perintah: `curl -s "https://crt.sh/?q=%25.zonetransfer.me&output=json" | jq -r '.[].name_value' | sort -u`
- Hasil: gagal, `jq: parse error: Invalid numeric literal at line 1, column 7`
- Interpretasi: `crt.sh` mengembalikan HTML/body kosong, bukan JSON; kemungkinan server sedang sibuk atau rate-limited.

### 3.6 Certificate Transparency (crt.sh) — Retry
- Perintah: script retry dengan header `Accept: application/json`, maksimal 5 attempt
- Hasil: berhasil pada attempt 1
- Subdomain ditemukan: `www.zonetransfer.me`, `zonetransfer.me`
- Perbandingan dengan AXFR: CT log hanya mencatat apex + www (sertifikat publik). Subdomain internal (`dc-office`, `vpn`, `owa`, dll.) tidak muncul karena tidak memiliki sertifikat SSL publik.
- Interpretasi: CT log dan AXFR saling melengkapi. AXFR memberi peta lengkap jika terbuka; CT log memberi petunjuk subdomain yang pernah punya sertifikat publik ketika AXFR tertutup.

## 4. Penilaian
- `zonetransfer.me` bukan domain mencurigakan; ini domain pelatihan yang sengaja mengaktifkan AXFR.
- AXFR terbuka membocorkan seluruh peta infrastruktur: host internal, kontak, konfigurasi layanan, dan kesalahan konfigurasi.
- Atribusi IP menunjukkan record `office`, `vpn`, `owa` mengarah ke penyedia cloud berbeda (Level 3, IBM Cloud, Microsoft), konsisten dengan domain latihan yang mengisi record dengan nilai contoh.
- Di dunia nyata, AXFR terbuka adalah misconfiguration kritis yang dapat memicu information disclosure dan menjadi titik awal reconnaissance.

## 5. Keterbatasan
- Data domain adalah data pelatihan, bukan produksi nyata.
- Tidak dilakukan pemindaian aktif terhadap IP yang ditemukan (sesuai batasan legal).
- Reverse DNS hanya dicek untuk `4.23.39.254`; `vpn` dan `owa` belum dicek.
- `crt.sh` hanya menangkap sertifikat publik (apex + www); subdomain internal tidak terlihat di CT log.

## 6. Pelajaran
- Zone transfer membocorkan seluruh zone file, termasuk record yang seharusnya internal.
- Whois netblock membantu atribusi IP ke penyedia cloud, tetapi tidak selalu menunjukkan pemilik akhir.
- `crt.sh` bisa gagal sementara dan perlu retry/alternatif; jangan langsung menyimpulkan "tidak ada data".
- CT log dan AXFR saling melengkapi: AXFR untuk peta lengkap, CT log untuk subdomain bersertifikat publik.
- Pemisahan fakta vs interpretasi penting dalam dokumentasi OSINT.

> Disclaimer: This observation is for educational/OSINT practice only. No active scanning was performed against non-authorized systems.
