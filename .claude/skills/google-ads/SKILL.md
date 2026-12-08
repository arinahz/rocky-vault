---
name: google-ads
description: Playbook Google Ads untuk SME Malaysia, guna Claude + Composio. Guna skill ni untuk SEMUA task Google Ads - setup Search campaign, Demand Gen, keyword & negative keyword, RSA headline/description, conversion tracking (GTM, klik WhatsApp), laporan harian/mingguan, dashboard prestasi, flag ad group, optimasi 7 hari pertama, dan urus Manager Account (MCC) serta akaun client. Trigger bila user sebut "Google Ads", "Adwords", "MCC", "manager account", "Search campaign", "Demand Gen", "PMax", "keyword", "negative keyword", "CPC", "CPA", "Quality Score", "search terms", "GTM conversion", atau minta tarik/ubah data akaun Ads.
---

# Google Ads (Claude x Composio)

Sumber: bahan Kelas Live "Claude x Google Ads" oleh Mohamad Hamiddi (Jom Digital), Dis 2026. Fail asal dalam vault: `Resources/Google Ads/`.

## Cara guna skill ni

1. Kenal pasti fasa task (lihat jadual bawah) dan buka fail rujukan yang padan.
2. Untuk apa-apa yang baca/tulis akaun Ads, guna Composio toolkit **Google Ads** (cari dengan `COMPOSIO_SEARCH_TOOLS`, query GAQL untuk baca, `GOOGLEADS_BATCH_MUTATE` atau tool mutate setara untuk tulis).
3. Sentiasa sahkan **akaun mana**: Customer ID client vs MCC ID. Akaun bawah MCC perlukan `login-customer-id` = MCC ID (10 digit, tanpa sengkang). Lihat `references/mcc-manager-account.md`.

| Task | Rujukan |
|---|---|
| Setup MCC, link/tambah akaun client, akses Composio ke akaun client | `references/mcc-manager-account.md` |
| Flow penuh 5 fasa, checklist pra-launch, rutin D1/D3/D7 | `references/playbook-fasa.md` |
| Prompt siap guna (Search setup, negative keyword, laporan, tindakan) | `references/prompts.md` |
| Tarik data untuk dashboard, peraturan flag, format JSON | `references/dashboard-data.md` |

Dashboard sedia guna (buka dalam browser, offline): `Resources/Google Ads/dashboard-google-ads.html`.

## Peraturan wajib (jangan langgar)

- **Tulis ke akaun hanya selepas user approve.** Setiap perubahan: jalankan dengan `validate_only: true` dulu, tunjuk apa yang akan berubah, tunggu "approve", baru hantar betul-betul. Ini termasuk pause, ubah bajet, bidding, tambah keyword/negative.
- Jangan letak Customer ID client dalam output yang akan dikongsi (laporan WhatsApp group, JSON dashboard).
- Kos dari API dalam micros: bahagi 1,000,000.
- Claude tak nampak search volume sendiri. Untuk keyword research, minta user export **Keyword Planner CSV** dulu. Jangan reka angka volume.

## Default setup Search campaign (SME Malaysia)

- Search campaign **wajib ada website** (1 page cukup): hero, servis, bukti, CTA WhatsApp, privacy policy, alamat & telefon sebenar, thank-you page atau event klik WhatsApp. Tanpa ni risiko suspend.
- Lokasi: pilih **Presence** (bukan default "Presence or interest").
- **Matikan Display Network dan Search Partners** (default ON, bakar bajet).
- Keyword: **phrase match**, split ad group ikut tema (naik CTR & Quality Score), padankan keyword dengan headline.
- RSA: isi penuh **15 headline, 4 description**, sitelink, callout, asset lain.
- Bisnes lokal: sambung Google Business Profile.
- Klinik/healthcare: elak claim "sembuh", "terbaik", before-after (polisi healthcare).
- Conversion utama SME Malaysia: **klik WhatsApp** (link wa.me) lewat GTM. Test dengan Tag Assistant sebelum publish.
- Bidding akaun baru: mula Max Clicks (boleh letak had CPC). Tukar ke **Max Conversions bila dah ±30 conversion**.

## Default Demand Gen

- Fokus YouTube (Discover, Gmail, YouTube).
- Wajib logo 1:1 + nama bisnes, kalau tak, tak boleh publish.
- 3 poster 1:1 (1200x1200) + 1.91:1 (1200x628) untuk coverage YouTube.
- 3 set headline + description, final URL dengan UTM.
- Audience manual: lokasi, umur, interest/topic (household income selalunya tiada di MY).
- Bidding mula Max Clicks.

## Threshold flag (default, boleh ubah per client)

- **Kritikal**: kos/conversion > 3x sasaran CPA, atau 0 conversion tapi kos dah cecah 3x sasaran CPA. Tindakan biasa: pause ad group.
- **Amaran**: CPC > had (default RM5; klinik/legal boleh RM10+), atau CTR Search < 2% selepas 100 paparan.
- Benchmark kasar dalam bahan kelas: CTR Search sihat biasanya > 5%, CTR Demand Gen 0.5% hingga 2%.

## Format laporan harian (8 pagi)

Semalam vs purata 7 hari, kempen yang kena flag, **1 cadangan tindakan**. Search dan Demand Gen diasingkan. Push notification ke phone untuk notify sahaja; data dan tindakan dalam dashboard.
