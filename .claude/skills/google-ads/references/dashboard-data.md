# Data untuk dashboard (`Resources/Google Ads/dashboard-google-ads.html`)

Dashboard tu fail HTML offline. Data hanya kekal dalam browser user. Cara guna:
1. Buka fail dalam browser, tekan **Salin prompt data**.
2. Tampal dalam Claude yang dah sambung ke Composio Google Ads.
3. Claude pulangkan SATU blok JSON. Tampal dalam kotak "Muat data", tekan Muat data.

Bila user minta "data untuk dashboard", pulangkan JSON ikut struktur ni sahaja, tanpa penjelasan.

## Struktur JSON

```
{
  "CAMPAIGNS": {"7":[...],"14":[...],"30":[...]},
  "ZERO_AG": [...],
  "AG_ACTIVE": {"7":[...],"14":[...],"30":[...]},
  "CONVTYPES": {"7":[...],"14":[...],"30":[...]},
  "DAILY": [...]
}
```

Tempoh "7", "14", "30" = 7, 14, 30 hari lepas (tak termasuk hari ini). Kos dalam unit penuh (cost_micros / 1,000,000), mata wang ikut akaun.

- `CAMPAIGNS[t]`: satu baris setiap kempen yang ada data atau status ENABLED/PAUSED:
  `[campaign_id, nama, status, saluran, bidaan, bajet_harian, kos, paparan, klik, conversions]`
  saluran = `SEARCH` atau `DEMAND_GEN`. bidaan = `bidding_strategy_type`.
- `AG_ACTIVE[t]`: satu baris setiap ad group Search yang ada paparan dalam tempoh:
  `[ad_group_id, nama, status_adgroup, campaign_id, status_kempen, saluran, kos, paparan, klik, conversions]`
- `ZERO_AG`: ad group Search tanpa paparan dalam 30 hari:
  `[ad_group_id, nama, status_adgroup, campaign_id, status_kempen, saluran]`
- `CONVTYPES[t]`: `[campaign_id, saluran, nama_conversion_action, conversions]` ikut `segments.conversion_action_name`.
- `DAILY`: 30 hari lepas, Search sahaja, satu baris sehari: `[YYYY-MM-DD, kos, klik, conversions]`, susun lama ke baru.

Sertakan semua kempen termasuk PAUSED. **Jangan letak Customer ID dalam JSON.**

## Contoh GAQL

Kempen (ganti tempoh `LAST_7_DAYS`, `LAST_14_DAYS`, `LAST_30_DAYS`):
```sql
SELECT campaign.id, campaign.name, campaign.status,
       campaign.advertising_channel_type, campaign.bidding_strategy_type,
       campaign_budget.amount_micros,
       metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.conversions
FROM campaign
WHERE segments.date DURING LAST_7_DAYS
  AND campaign.status IN ('ENABLED','PAUSED')
```

Ad group Search:
```sql
SELECT ad_group.id, ad_group.name, ad_group.status, campaign.id, campaign.status,
       metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.conversions
FROM ad_group
WHERE segments.date DURING LAST_7_DAYS
  AND campaign.advertising_channel_type = 'SEARCH'
  AND metrics.impressions > 0
```

Jenis conversion:
```sql
SELECT campaign.id, campaign.advertising_channel_type,
       segments.conversion_action_name, metrics.conversions
FROM campaign
WHERE segments.date DURING LAST_7_DAYS AND metrics.conversions > 0
```

Harian:
```sql
SELECT segments.date, metrics.cost_micros, metrics.clicks, metrics.conversions
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.advertising_channel_type = 'SEARCH'
```
(Jumlahkan ikut tarikh.)

## Logik flag dashboard (default sasaran CPA RM31, had CPC RM5)

- `flag_cpa`: kalau ada conversion, kos/conv > 3x sasaran CPA. Kalau 0 conversion, kos >= 3x sasaran CPA. Tahap **kritikal**, cadangan: pause ad group.
- `flag_cpc`: CPC > had. Tahap **amaran**, cadangan: had CPC pada kempen Search (Maximize Clicks + cpc bid ceiling).
- `flag_ctr`: paparan >= 100 dan CTR < 2%. Tahap **amaran**, cadangan: semak keyword & headline (tiada perubahan automatik).
- Ad group yang PAUSED masih boleh ada kos dalam tempoh (berjalan sebelum di-pause). Ia kekal dalam jadual tapi tiada cadangan pause.
