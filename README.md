# Thai Province Data

[![GitHub stars](https://img.shields.io/github/stars/kongvut/thai-province-data.svg)](https://github.com/kongvut/thai-province-data/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/kongvut/thai-province-data.svg)](https://github.com/kongvut/thai-province-data/network)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

ชุดข้อมูล **จังหวัด / อำเภอ / ตำบล** ของประเทศไทย พร้อมใช้หลายรูปแบบ (CSV, JSON, SQL, XLSX, XML) และ API JSON ผ่าน GitHub raw URL

ไทย | [English](README.en.md)

> **v3** — schema แยก `name` ออกจาก `prefix` เป็น nested object (breaking change)
> **v3.1** — `geography.name` เป็น nested `{th, en}` เช่นกัน (ทุก entity nested สอดคล้องกันแล้ว)
> รายละเอียด + migration ที่ [CHANGELOG.md](CHANGELOG.md) · [Releases](https://github.com/kongvut/thai-province-data/releases) · shape เก่าคงอยู่ที่ [api/v2/](api/v2/) และ [formats-v2/](formats-v2/)
> นำข้อมูลนี้ไปใช้ต่อ? กรุณาอ้างอิง [thai-province-data](https://github.com/kongvut/thai-province-data) — ดู [NOTICE](NOTICE)

[![Demo cascade select จังหวัด → อำเภอ → ตำบล พร้อม postal code และ address ที่ resolve จาก API](docs/images/demo-cascade-select.png)](https://codesandbox.io/p/sandbox/thailand-province-demo-api-k3st7)

---

## โครงสร้าง

```
AGENTS.md                   → project context for AI coding agents
NOTICE                      → data lineage, attribution & terms
api/latest/                → v3 nested JSON (primary)
api/v2/                    → frozen v2 snapshot (legacy)
api/v1/                    → frozen v1 (amphure/tambon naming)
data/raw/                  → JSON source of truth
data/spec/                 → JSON Schema (validator + pipeline input)
formats/                   → v3 export: csv/json/sql/xlsx/xml
formats-v2/                → frozen v2 formats (legacy)
docs/                      → schema.md, diagram.md, images/
scripts/                   → pipeline (validate, export, make)
```

## Schema

Source-of-truth = `data/spec/*.json` (validator และ pipeline อ่านจากไฟล์นี้ตรง ๆ)

| entity | fields |
|---|---|
| `geography` | `id`, `name{th,en}` (ไม่มี `prefix`) |
| `province` | `id`, `name{th,en}`, `prefix` (null), `geography_id`, timestamps |
| `district` | `id`, `name{th,en}`, `prefix{th,en}`, `province_id`, timestamps |
| `sub_district` | `id`, `zip_code`, `name{th,en}`, `prefix{th,en}`, `district_id`, `lat`, `long`, timestamps |

ตัวอย่าง district:

```json
{
  "id": 1001,
  "name":   { "th": "พระนคร", "en": "Phra Nakhon" },
  "prefix": { "th": "เขต",    "en": "Khet" },
  "province_id": 1
}
```

**Display** — ชื่อเต็มคือ `prefix` + `name` (ไทยติดกัน อังกฤษคั่น space) — `province.prefix === null` ใช้ `name` อย่างเดียว · รหัสไปรษณีย์อยู่ที่ `sub_district.zip_code`

**JavaScript** (ESM — ใช้ top-level `await`)

```js
const BASE = "https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest";

// v3: name/prefix เป็น {th, en}; province.prefix เป็น null
const display = (row, locale = "th") => {
  const name = row?.name?.[locale] ?? "";
  const prefix = row?.prefix?.[locale] ?? "";
  return (locale === "th" ? `${prefix}${name}` : `${prefix} ${name}`).trim();
};

// ตำบล → อำเภอ → จังหวัด + รหัสไปรษณีย์ (ต้องเรียงตามลำดับนี้)
const address = (locale, ...rows) =>
  [...rows.map((r) => display(r, locale)), rows[0]?.zip_code]
    .filter(Boolean)
    .join(" ");

const provinces = await (await fetch(`${BASE}/province_with_district_and_sub_district.json`)).json();
const bkk = provinces.find((p) => p.id === 1);
const khet = bkk.districts.find((d) => d.id === 1001);
const sub = khet.sub_districts.find((s) => s.id === 100101);

console.log(display(sub));   // แขวงพระบรมมหาราชวัง
console.log(display(khet));  // เขตพระนคร
console.log(display(bkk));   // กรุงเทพมหานคร   ← prefix === null
console.log(sub.zip_code);   // 10200
console.log(address("th", sub, khet, bkk));
// แขวงพระบรมมหาราชวัง เขตพระนคร กรุงเทพมหานคร 10200
console.log(address("en", sub, khet, bkk));
// Khwaeng Phra Borom Maha Ratchawang Khet Phra Nakhon Bangkok 10200
```

**Python**

```python
import json
import urllib.request

BASE = "https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest"

# v3: name/prefix เป็น {th, en}; province.prefix เป็น null
def display(row, locale="th"):
    name = (row.get("name") or {}).get(locale) or ""
    prefix = (row.get("prefix") or {}).get(locale) or ""
    return f"{prefix}{name}" if locale == "th" else f"{prefix} {name}".strip()


# ตำบล → อำเภอ → จังหวัด + รหัสไปรษณีย์ (ต้องเรียงตามลำดับนี้)
def address(locale, *rows):
    parts = [display(r, locale) for r in rows]
    zip_code = (rows[0] or {}).get("zip_code") if rows else None
    if zip_code is not None:
        parts.append(str(zip_code))
    return " ".join(p for p in parts if p)


with urllib.request.urlopen(f"{BASE}/province_with_district_and_sub_district.json") as r:
    provinces = json.load(r)

bkk = next(p for p in provinces if p["id"] == 1)
khet = next(d for d in bkk["districts"] if d["id"] == 1001)
sub = next(s for s in khet["sub_districts"] if s["id"] == 100101)

print(display(sub))     # แขวงพระบรมมหาราชวัง
print(display(khet))    # เขตพระนคร
print(display(bkk))     # กรุงเทพมหานคร   ← prefix === null
print(sub["zip_code"])  # 10200
print(address("th", sub, khet, bkk))
# แขวงพระบรมมหาราชวัง เขตพระนคร กรุงเทพมหานคร 10200
print(address("en", sub, khet, bkk))
# Khwaeng Phra Borom Maha Ratchawang Khet Phra Nakhon Bangkok 10200
```

**Tabular exports** (CSV/SQL/XLSX) flatten เป็น `<field>_th` / `<field>_en` columns; JSON/XML เก็บ nested

รายละเอียด + ERD: [docs/schema.md](docs/schema.md), [docs/diagram.md](docs/diagram.md)

---

## API URLs (GitHub raw)

| endpoint | URL |
|---|---|
| province | [`https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/province.json`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/province.json) |
| district | [`…/api/latest/district.json`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/district.json) |
| sub_district | [`…/api/latest/sub_district.json`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/sub_district.json) |
| province → districts → sub_districts | [`…/api/latest/province_with_district_and_sub_district.json`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/province_with_district_and_sub_district.json) |
| sub_district → district → province | [`…/api/latest/sub_district_with_district_and_province.json`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/sub_district_with_district_and_province.json) |

```bash
curl -s https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/province.json | jq '.[0:3]'
```

React dropdown demo (cascade อำเภอ/ตำบล): <https://codesandbox.io/p/sandbox/thailand-province-demo-api-k3st7>

---

## Formats URLs (GitHub raw)

**Formats** — `formats/<format>/<table>.<ext>` (20 ไฟล์ · CSV/SQL/XLSX flatten เป็น `name_th`/`name_en`/`prefix_th`/`prefix_en`)

| format | ตัวอย่าง `provinces` |
|---|---|
| CSV | [`…/formats/csv/provinces.csv`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/formats/csv/provinces.csv) |
| JSON | [`…/formats/json/provinces.json`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/formats/json/provinces.json) |
| SQL | [`…/formats/sql/provinces.sql`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/formats/sql/provinces.sql) |
| XLSX | [`…/formats/xlsx/provinces.xlsx`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/formats/xlsx/provinces.xlsx) |
| XML | [`…/formats/xml/provinces.xml`](https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/formats/xml/provinces.xml) |

`<table>` = `geographies` | `provinces` | `districts` | `sub_districts`

> **ภูมิภาค (`geographies`) ไม่มีใน `api/latest/`** — อยู่แค่ใน `formats/` เท่านั้น

---

## ใช้งานด้วยโค้ด

**Python**
```python
import requests

url = "https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/district.json"
districts = requests.get(url).json()

d = next(x for x in districts if x["id"] == 1001)   # เขตพระนคร
display_th = f"{d['prefix']['th']}{d['name']['th']}"   # "เขตพระนคร"
```

**Node.js**
```js
const url = "https://raw.githubusercontent.com/kongvut/thai-province-data/refs/heads/master/api/latest/district.json";
const districts = await (await fetch(url)).json();

const d = districts.find((x) => x.id === 1001);   // เขตพระนคร
const displayTh = `${d.prefix.th}${d.name.th}`;   // "เขตพระนคร"
```

---

## Pipeline

**แนะนำ: Docker** (ไม่ต้อง setup Python/dependencies เอง; ตรงกับ CI):

```bash
docker compose build
docker compose run --rm make
```

**Local Python** (ถ้าไม่สะดวกใช้ Docker — ต้องมี `pandas` + `openpyxl`):

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -U pandas openpyxl
python3 scripts/make.py
```

รายละเอียด script ทีละ step: [scripts/readme.md](scripts/readme.md)

---

## พัฒนาต่อ

- อ่าน [CONTRIBUTING.md](CONTRIBUTING.md) ก่อนเปิด PR
- **ห้ามแก้** ไฟล์ใน `api/v1/`, `api/v2/`, `formats-v2/` (frozen legacy snapshots)
- district/sub_district row ใหม่ต้องใส่ `prefix` ให้ถูกประเภท (เขต/แขวง สำหรับ กทม.; อำเภอ/ตำบล สำหรับต่างจังหวัด) — ดู rule ใน CONTRIBUTING.md

## แหล่งที่มา

ข้อมูลดิบมาจาก **กรมการปกครอง** (DOPA) และ **ไปรษณีย์ไทย** — เป็นข้อมูลทางการ

schema, pipeline, CI และ export ทุก format เป็นงานของ repo นี้และผู้ร่วมพัฒนา · นำไปใช้ต่อ กรุณาอ้างอิง [thai-province-data](https://github.com/kongvut/thai-province-data) — รายละเอียดใน [NOTICE](NOTICE) · สัญญาอนุญาตใน [LICENSE](LICENSE)

## History

Breaking changes + migration notes: [CHANGELOG.md](CHANGELOG.md)

## License

MIT © 2025 Kongvut Sangkla: [LICENSE](LICENSE)
