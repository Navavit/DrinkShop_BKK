# Bangkok Shops & Restaurants Scraper

Jupyter notebook ดึงข้อมูล POI (ร้านค้า ร้านอาหาร ผับ บาร์ คาเฟ่ ฯลฯ) ในพื้นที่กรุงเทพมหานครจาก **OpenStreetMap** + **Google Maps Places API** พร้อม visualize และ export เป็น CSV

## Features

- ดึงจาก 2 แหล่ง: OpenStreetMap (Overpass API) และ Google Maps Places API (New)
- Dedupe ซ้ำซ้อน 3 ชั้น:
  1. Unique ID ภายใน source
  2. จับคู่ด้วยเบอร์โทร / website
  3. Fuzzy name match + spatial proximity (ระยะ < 80 m)
- Visualize:
  - Bar chart จำนวนร้านตามประเภท
  - Pie chart สัดส่วน source
  - Histogram + average rating
  - Interactive Folium map (cluster + popup รายละเอียดร้าน)
  - Heatmap ความหนาแน่น
- Export เป็น CSV (UTF-8 BOM — เปิด Excel ภาษาไทยได้ตรง)

## ข้อมูลที่ได้

| Field | คำอธิบาย |
|---|---|
| source | `osm` หรือ `google` |
| name | ชื่อร้าน |
| lat, lon | พิกัด |
| category | ประเภทร้านดิบ (เช่น `restaurant`, `cafe`, `bar`) |
| category_group | หมวดใหญ่ (Restaurant / Cafe / Bar-Pub / ...) |
| opening_hours | เวลาเปิด-ปิด |
| phone, website, address | ข้อมูลติดต่อ |
| rating, user_rating_count | คะแนน Google |
| price_level | ระดับราคา |

## Setup

```bash
# 1. Clone
git clone <your-repo-url>
cd DrinkShop

# 2. (ทางเลือก) ใส่ Google Maps API key
cp .env.example .env
# แก้ .env ใส่ API key จริง (.env จะถูก git ignore)

# 3. เปิด Jupyter
jupyter notebook bangkok_shops_scraper.ipynb
```

Cell แรกจะ `%pip install` dependencies ให้อัตโนมัติ

## Google Maps API key

- ถ้าไม่ใส่ key notebook จะใช้เฉพาะ OSM (ยังทำงานได้ปกติ แต่ไม่มี rating)
- ขอ key ที่ [Google Cloud Console](https://console.cloud.google.com/apis/credentials) เปิด Places API (New)
- **ตั้ง restriction** (HTTP referrer / IP) เพื่อกัน key รั่ว
- คาดการณ์ค่าใช้จ่าย: ~900 API calls × $0.032 = **~$30 USD ต่อการรัน 1 รอบเต็ม กทม.**

## ไฟล์ output

| ไฟล์ | คำอธิบาย |
|---|---|
| `bangkok_shops.csv` | ข้อมูลร้านทั้งหมด (หลัง dedupe) |
| `bangkok_map.html` | แผนที่ interactive พร้อม cluster |
| `bangkok_heatmap.html` | Heatmap ความหนาแน่น |

## License

MIT
