# Google Ads Manager Account (MCC)

> Nota: langkah UI di bawah ditulis dari pengetahuan umum, belum disahkan dengan Google Ads Help pada Dis 2026 (support.google.com tak dapat dicapai dari sesi ini). Label menu Google kerap bertukar. Kalau label lain sedikit, cari menu yang setara.

## Konsep

- **MCC (manager account)**: akaun "payung". Ia sendiri tak jalankan iklan. Ia pegang akses ke banyak akaun client.
- **Akaun client**: akaun Google Ads biasa tempat kempen berjalan. Billing kekal pada akaun client (kecuali guna consolidated billing).
- Satu login (email) MCC = akses ke semua akaun client yang dah link. Client tak perlu share password.
- Client boleh putuskan link bila-bila masa.

## Cara 1: Link akaun client yang SEDIA ADA

Dalam MCC:
1. Menu kiri: **Accounts** > **Sub-account settings** (atau "Performance" view akaun).
2. Tekan butang biru **+**.
3. Pilih **Link existing account**.
4. Masukkan **Customer ID** client (format 123-456-7890, client boleh nampak di penjuru kanan atas akaun mereka).
5. **Send request** / **Send invitation**.
6. Status jadi "Pending" sehingga client terima.

Client terima dalam akaun mereka:
1. Login Google Ads akaun client.
2. **Admin** (ikon gear) > **Access and security** > tab **Managers**.
3. Nampak permintaan dari MCC anda > **Accept** (atau "Grant access").

Tips: hantar client screenshot langkah ni. Pastikan email client yang login tu ada akses **Admin** pada akaun mereka, kalau tak, tak boleh accept.

## Cara 2: Cipta akaun client BARU terus bawah MCC

1. MCC > **Accounts** > **Sub-account settings** > **+** > **Create new account**.
2. Isi nama akaun (cadangan: `[Nama Bisnes] - Google Ads`), **mata wang MYR**, **zon waktu (GMT+08:00) Kuala Lumpur**. Kedua-dua ni **tak boleh ditukar** selepas cipta.
3. Siapkan billing (kad client sendiri lebih selamat) dan advertiser verification atas nama bisnes client.
4. Beri client akses sebagai user: akaun client > **Admin** > **Access and security** > **Users** > **+**, masukkan email client, pilih tahap akses.

Bila guna cara ni: client belum ada akaun langsung. Kalau client dah ada akaun dengan history, guna Cara 1 supaya data lama tak hilang.

## Senarai semak lepas link

- [ ] Akaun client keluar dalam senarai Accounts MCC, status aktif
- [ ] Billing client aktif
- [ ] Advertiser verification client siap
- [ ] Conversion action client wujud (atau rancang setup GTM)
- [ ] Rekod dalam vault: nama client, Customer ID, tarikh link, sasaran CPA, had CPC

## Putuskan link (unlink)

- Dari MCC: **Accounts** > **Sub-account settings** > tanda akaun > **Edit** / menu tindakan > **Unlink**.
- Atau client buang sendiri: **Admin** > **Access and security** > **Managers** > buang MCC.

## Had (sahkan dalam Help Center sebelum janji pada client)

- Satu akaun client boleh link ke beberapa manager account (setahu saya sehingga 5).
- Bilangan akaun yang MCC baru boleh **cipta** dihadkan dan naik ikut spend; bilangan yang boleh **link** jauh lebih besar.

## Composio + MCC (supaya Claude boleh urus semua client)

- Connect toolkit Google Ads dalam Composio dengan **email yang login MCC**.
- Setiap request ke akaun client:
  - `customer_id` = Customer ID **client** (10 digit, tanpa sengkang)
  - `login-customer-id` = ID **MCC** (10 digit, tanpa sengkang)
- Test: "Guna Composio Google Ads, senaraikan semua akaun client bawah MCC [MCC_ID]" (GAQL: `SELECT customer_client.id, customer_client.descriptive_name, customer_client.status FROM customer_client WHERE customer_client.level = 1`).
- Error biasa:
  - `USER_PERMISSION_DENIED`: biasanya lupa `login-customer-id`, atau link belum diterima client.
  - `CUSTOMER_NOT_FOUND` / ID salah: guna ID tanpa sengkang, pastikan bukan ID MCC yang dimasukkan sebagai customer_id.
  - Data kosong: anda query akaun MCC sendiri. MCC tiada kempen, query akaun client.

## Nota Composio (diuji 2026-12-08)

- `GOOGLEADS_LIST_ACCESSIBLE_CUSTOMERS`: senarai akaun yang login boleh capai terus. Tak beritahu mana MCC.
- `GOOGLEADS_LIST_SUB_ACCOUNTS` dengan `customer_id` = MCC ID: cara paling cepat dapat senarai client (nama, ID, status). Cuba setiap ID dari senarai accessible; yang pulangkan sub_accounts tu MCC.
- Tool GAQL (`GOOGLEADS_SEARCH_GAQL`, `GOOGLEADS_SEARCH_STREAM_GAQL`) tak ada parameter login-customer-id. Ia guna setting sambungan. Kalau sambungan dibuat untuk satu akaun client, query ke MCC/client lain akan dapat `USER_PERMISSION_DENIED`. Penyelesaian: buat satu sambungan Composio Google Ads khas untuk MCC (login-customer-id = MCC ID), beri alias "MCC", dan guna sambungan tu untuk semua client.
- User ada banyak sambungan Google Ads dalam Composio (satu per client). Mesti nyatakan `account` (ID sambungan) setiap kali panggil tool.
- Senarai client semasa: `Resources/Google Ads/Akaun Client MCC.md`.
