# survey_raw_data

โค้ดจาก Colab notebook `ads_survey.ipynb` แยกเป็นไฟล์ละหัวข้อ data ตามลำดับเซลล์ในโน้ตบุ๊ก ลบคอมเมนต์ อีโมจิ อีเมล และ key ออกแล้ว

รันใน Google Colab ตามลำดับเลขไฟล์ เพราะไฟล์หลังใช้ตัวแปรจากไฟล์ก่อนหน้า (เช่น `CONFIG`, `result`, `df`) ติดตั้งแพ็กเกจจาก `requirements.txt` ก่อน และใส่อีเมลของคุณเองใน `META_CONTACT_EMAIL` ก่อนดึงข้อมูลจาก SEC

| ไฟล์ | หัวข้อในโน้ตบุ๊ก | จำนวนเซลล์ |
|---|---|---|
| `00_pysimmmulator_simulation.py` | PySiMMMulator simulation (CONFIG, Meta CPM scaler, Google Search CPC scaler) | 15 |
| `01_kaggle_datasets.py` | Kaggle datasets (7 sets) | 9 |
| `02_holidays_thailand.py` | Thai holidays (holidays library) | 15 |
| `03_weather_open_meteo.py` | Weather (Open-Meteo, Bangkok) | 11 |
| `04_thai_festival_calendar.py` | Thai festival calendar (weekly) | 1 |
| `05_thai_school_term_calendar.py` | Thai school term calendar (สพฐ.) weekly, 2015-01-01 -> today | 1 |
| `06_thai_payday_calendar.py` | Thai payday calendar (daily + weekly) | 2 |
| `07_monthly_campaign_launch_calendar.py` | Monthly campaign launch calendar (daily + weekly) | 2 |
| `08_ad_account_structure.py` | Ad account structure (account / campaign / adset / ad) | 2 |
| `09_campaign_settings_by_channel_rule.py` | Campaign settings by channel rule (objective / funnel / bidding) | 2 |
| `10_campaign_budget_and_settings_from_pysimmmulator.py` | Campaign budget & settings from PySiMMMulator spend | 2 |
| `11_clicks_and_cpc_for_facebook_instagram.py` | Clicks & CPC for Facebook / Instagram / TikTok / YouTube (WordStream CTR) | 2 |
| `12_planned_budget_and_budget_utilization.py` | Planned budget & budget utilization (flat plan = yearly spend / 12) | 2 |
| `13_cost_metrics.py` | Cost metrics: CPA / cost per lead / CPV / cost per install | 2 |
| `14_vat_and_fees_creative_production_cost.py` | VAT & fees + creative production cost (VAT rule + creative % of spend) | 2 |
| `15_reach_and_frequency_from_thai_ad.py` | Reach & frequency from Thai ad audience size (reach curve) | 2 |
| `16_viewable_impressions_device_type_and_os.py` | Viewable impressions, device type & OS (StatCounter Thailand + WordStream viewability) | 2 |
| `17_link_clicks_all_clicks_and_landing.py` | Link clicks, all clicks & landing page views (public ratios) | 2 |
| `18_engagement.py` | Engagement: likes / comments / shares (Metricool paid rate + Socialinsider mix) | 2 |
| `19_funnel_events.py` | Funnel events: add to cart / initiate checkout (MHI Meta funnel rates) | 2 |
| `20_conversion_value_roas_and_click_view.py` | Conversion value, ROAS & click/view-through split (sim + public split) | 2 |
| `21_orders_units_aov_revenue_net_and.py` | Orders, units, AOV, revenue_net & new vs returning customers (sim + public ratios) | 2 |
| `22_cogs_gross_margin_shipping_returns_profit.py` | COGS, gross margin, shipping, returns, profit & CLV (public benchmark rates) | 2 |
| `23_sales_channel_and_product_category_mix.py` | Sales channel & product category mix (ECDB Thailand 2025 category revenue) | 2 |
| `24_population_by_province.py` | Population by province (DOPA registered population, yearly 2015-2025) | 2 |
| `25_promotion_calendar.py` | Promotion calendar: double dates, payday sale, Black Friday (rule + public discount) | 2 |
| `26_branded_search_proxy.py` | Branded search proxy: Wikipedia pageviews of Shopee & Lazada (Wikimedia API, daily) | 2 |
| `27_owned_media_calendar.py` | Owned media calendar: organic posts, email, LINE OA, SMS/push (rule only) | 2 |
| `28_competitor_and_category_interest.py` | Competitor & category interest: Wikipedia pageviews (Shopee / Lazada / TikTok Shop / JD Central / Temu + e-commerce category) | 2 |
| `29_competitor_promo_competitor_price_and_share.py` | Competitor promo, competitor price & share of voice (marketplace rule + DAAT/Kantar Thai digital ad spend) | 2 |
| `30_fuel_price.py` | Fuel price: Bangkok retail petroleum prices (EPPO Table 9, monthly → daily) | 2 |
| `31_pm2_5.py` | PM2.5: Bangkok & vicinity daily (PCD stations 2015–2024 + Open-Meteo Air Quality 2022-08 →) | 2 |
| `32_general_online_interest_proxy.py` | General online interest proxy: Thai Wikipedia daily pageviews (whole site, Wikimedia API) | 2 |
| `33_event_flags.py` | Event flags: government stimulus, major events & platform changes (real dates, 2015–2025) | 2 |
| `34_lift_experiments.py` | Lift experiments: geo holdout & conversion lift (simulated from PySiMMMulator, 2015–2025) | 2 |
| `35_data_catalog_and_anomaly_flags.py` | Data catalog & anomaly flags (data_source / extracted_at / api_version / is_imputed / is_synthetic / anomaly_flag) | 2 |
