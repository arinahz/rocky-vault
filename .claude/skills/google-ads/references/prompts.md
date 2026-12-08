# Prompt siap guna

Ganti `[..]` sebelum guna. Untuk akaun client bawah MCC, mulakan prompt dengan:
"Guna Composio Google Ads, akaun [CUSTOMER_ID] bawah MCC [MCC_ID]."

## Setup Search campaign

> Check website [URL]. Cari keyword relevan: local-based, transactional & high intent, phrase match sahaja. Setup Search campaign, network Search only: lokasi [..] (Presence), budget RM[..]/hari, bidding [..]. Split ad group ikut tema untuk naikkan CTR & Quality Score. Padankan keyword dengan headline. Isi penuh semua headline, description & asset. Setup GTM supaya tahu trafik/leads datang dari campaign & ad mana.

Lampirkan Keyword Planner CSV bersama prompt ni.

## Negative keyword

> Jana senarai negative keyword untuk campaign ni. Buang: free / percuma, informational (cara, apa itu, maksud, DIY, tutorial), kerajaan (jawatan kosong, gaji, SPA, kerja kerajaan), pekerjaan (kerja, vacancy, hiring), dan brand pesaing. Tambah terus ke campaign.

(Tetap ikut peraturan approve: tunjuk senarai dulu, validate_only, baru tambah.)

## Pause ad group (dari flag kritikal)

> Guna Composio Google Ads, akaun [CUSTOMER_ID] bawah MCC [MCC_ID]. Pause ad group "[NAMA]" (ID [ID]) dalam kempen "[KEMPEN]". Sebab: [kos] untuk [n] conversion ([kos/conv] setiap satu), melebihi 3x sasaran CPA [RM]. Jalankan dengan validate_only dulu, tunjuk hasil, tunggu aku approve, baru tulis betul-betul.

Operasi:
```json
{"ad_group_operation":{"update":{"resourceName":"customers/CUSTOMER_ID/adGroups/AD_GROUP_ID","status":"PAUSED"},"updateMask":"status"}}
```

## Had CPC kempen

> Guna Composio Google Ads, akaun [CUSTOMER_ID] bawah MCC [MCC_ID]. Hadkan bidaan CPC kempen "[KEMPEN]" (ID [ID]) pada RM[X] (Maximize Clicks dengan CPC bid ceiling). Jalankan dengan validate_only dulu, tunjuk hasil, tunggu aku approve, baru tulis betul-betul.

Operasi:
```json
{"campaign_operation":{"update":{"resourceName":"customers/CUSTOMER_ID/campaigns/CAMPAIGN_ID","targetSpend":{"cpcBidCeilingMicros":"5000000"}},"updateMask":"target_spend.cpc_bid_ceiling_micros"}}
```

## Semak CTR rendah (tiada perubahan automatik)

> Guna Composio Google Ads, akaun [CUSTOMER_ID] bawah MCC [MCC_ID]. Ad group "[NAMA]" (kempen "[KEMPEN]") ada CTR [x]% dari [n] paparan. Tarik search terms dan keyword ad group ni, cadangkan negative keyword dan penambahbaikan headline. Jangan ubah apa-apa lagi, tunjuk cadangan dulu.

## Laporan harian 8 pagi

> Guna Composio Google Ads, akaun [CUSTOMER_ID] bawah MCC [MCC_ID]. Tarik metrik semalam dan purata 7 hari sebelumnya, asingkan Search dan Demand Gen (kos, klik, CPC, CTR, conversion, kos/conversion; CPM untuk Demand Gen). Flag ad group: kos/conv > 3x sasaran CPA RM[..], 0 conversion tapi kos >= 3x CPA, CPC > RM[..], CTR < 2% selepas 100 paparan. Tulis laporan pendek: semalam vs purata 7 hari, kempen/ad group kena flag, 1 cadangan tindakan. Jangan ubah apa-apa dalam akaun.

## Laporan 7 hari (D7, untuk WhatsApp group client)

> Sama seperti laporan harian tetapi tempoh 7 hari lepas, dengan trend harian. Format untuk WhatsApp: ringkas, tiada Customer ID, angka dalam RM.
