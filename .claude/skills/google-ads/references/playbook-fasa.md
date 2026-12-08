# Playbook 5 fasa (dari flow sesi Jom Digital)

## Fasa 0: Sebelum mula (checklist client)

- Akaun Google Ads + billing + advertiser verification siap
- Akaun Composio
- Plan Claude berbayar (untuk connectors / MCP)
- Chrome + extension Claude dipasang (untuk computer control)
- Akaun GTM
- Google Business Profile dah claim
- Logo 1:1 + 3 gambar bisnes sebenar

## Fasa 1: Sambung & siapkan website

**01 Claude <-> Composio**
- Daftar Composio, salin URL MCP.
- Dalam Claude: tambah custom MCP Composio (connectors), tampal URL.
- Test: "senaraikan tools Composio yang ada".

**02 Composio <-> Google Ads**
- Connect toolkit Google Ads dalam Composio (login dengan email yang ada akses MCC).
- Pastikan Customer ID betul (MCC vs akaun client).
- Akaun bawah MCC: set `login-customer-id` = MCC ID.
- Test: "tarik senarai campaign aku".

**03 Website express**
- Prompt Claude: 1 page, hero, servis, bukti, CTA WhatsApp.
- Host: Vercel / Netlify / Cloudflare Pages + domain.
- Wajib: thank-you page atau event klik WhatsApp, privacy policy, alamat & telefon sebenar.
- Publish, pasang GTM dari awal.

## Fasa 2: Search campaign

**04 Komponen Search**
- Campaign: lokasi (Presence), bajet, bidding, bahasa, ad schedule.
- Matikan Display Network & Search Partners.
- Ad group: keyword ikut tema, phrase match, + senarai negative keyword.
- Ads (RSA): 15 headline, 4 description, sitelink, callout, extension lain.
- Bisnes lokal: sambung GBP. Klinik: elak claim sembuh/terbaik/before-after.

**05 Conversion tracking**
- Tentukan dulu apa dikira conversion: klik WhatsApp (paling biasa), borang, atau call.
- Manual: GTM, trigger klik link `wa.me`, conversion tag Google Ads.
- Test dengan Tag Assistant preview sebelum publish.
- Alternatif: Claude computer control buat setup sama dalam browser (wajib extension Claude dalam Chrome).

**06 Command Claude**
- Beri data dulu: Keyword Planner CSV.
- Guna prompt setup + prompt negative keyword dalam `prompts.md`.

## Fasa 3: Demand Gen, laporan & dashboard

**07 Demand Gen**: lihat default dalam SKILL.md. Sediakan 3 poster siap sebagai backup kalau image generation gagal.

**08 Laporan auto 8 pagi**: schedule Claude setiap hari 8 pagi, tarik metrik semalam lewat Composio. Template: semalam vs purata 7 hari, kempen kena flag, 1 cadangan tindakan.

**09 Dashboard**: tarik metrik harian, Search & Demand Gen diasingkan, trend 7 hari (bukan total sahaja), threshold CPC per kempen, flag (CTR < 2%, 0 conversion lepas spend RM X, search term tak relevan), seksyen "Cadangan AI" dengan butang Approve.

Metrik ikut saluran:

| Metrik | Search | Demand Gen |
|---|---|---|
| Cost / spend | ya | ya |
| CPM | tidak | ya |
| CPC | ya | ya |
| CTR | ya | ya |
| Conversion | ya | ya |
| Cost per conversion | ya | ya |
| Jenis conversion | ya | tidak |

## Fasa 4: 7 hari pertama selepas publish

**D1: Check approval**
- Semua ad & asset approved? Disapproved: baiki ikut polisi, submit semula.
- Conversion tag fire? Test klik WhatsApp sendiri, check dalam Google Ads.
- Spend jalan? Kalau RM0: check billing, status campaign, ad schedule.

**D3: Search terms ke negative**
- Buka Search terms report.
- Term tak relevan: tambah negative keyword.
- Term bagus yang belum ada: tambah sebagai keyword phrase.
- CTR ad group < 2%: semak headline vs keyword, tema tak padan.

**D7: Review & scale**
- Pause ad group kena flag (3x CPA / CPC tinggi).
- Naikkan bajet kempen yang dah ada conversion.
- Tukar bidding ke Max Conversions bila dah ±30 conversion.
- Jalankan prompt laporan 7 hari, kongsi dalam WhatsApp group.
