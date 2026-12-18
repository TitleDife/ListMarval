---
title: MCU Watch Map to Secret Wars
tags: [mcu, marvel, watch-order]
source: https://claude.ai/artifact/H2QL9ZYcmGL2Dxjn8d4Czx
updated: 2026-12-18
---

# MCU → Secret Wars: แผนผังลำดับการดู

อ่านซ้าย → ขวา แล้วลงแถวถัดไป เส้นหลักทุกสายไปบรรจบที่ **Avengers: Doomsday** (ฉาย 18 ธ.ค. 2026) และ **Avengers: Secret Wars** (ฉาย 17 ธ.ค. 2027)
เส้นประ = เรื่องเสริมที่ข้ามได้ · ข้อมูลล่าสุด ณ 18 ธ.ค. 2026 · มีเวลา 1 ปี ดูประมาณ 1 แถวต่อเดือนก็ทัน

> ต้นฉบับ (Whiteboard): [MCU Watch Map to Secret Wars](https://claude.ai/artifact/H2QL9ZYcmGL2Dxjn8d4Czx)

**สี:** 🟦 เส้นหลัก (ควรดู) · ⬜ เสริม / ข้ามได้ · 🟧 จักรวาลอื่น · 🟨 ปลายทาง

## ผัง

```mermaid
flowchart LR
    subgraph S1["ภาค 1 · Infinity Saga (2008–2019)"]
        direction LR
        A1["Phase 1<br/>Iron Man · Hulk · Iron Man 2 · Thor · Captain America: TFA"]
        A2["The Avengers (2012)<br/>ทีมแรก · Loki · Thanos เริ่มปรากฏ"]
        A3["Phase 2<br/>Iron Man 3 · Thor 2 · Winter Soldier · Guardians 1–2"]
        A4["Ultron → Civil War<br/>Age of Ultron · Ant-Man · Civil War"]
        A5["Phase 3 กลาง<br/>Doctor Strange · Black Panther · Homecoming · Ragnarok"]
        A6["Infinity War<br/>+ Ant-Man & Wasp · Captain Marvel"]
        A7["Endgame (2019)<br/>แล้วดู Far From Home"]
        A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
    end

    subgraph S2["ภาค 2 · Phase 4 (2021–22) — เปิดมัลติเวิร์ส"]
        direction LR
        B1["WandaVision<br/>ต้นทางของ Doctor Strange 2"]
        B2["Falcon & Winter Soldier<br/>Sam Wilson รับโล่"]
        B3["Loki ซีซัน 1<br/>TVA · มัลติเวิร์ส · Kang"]
        B4["Phase 4 เสริม<br/>Black Widow · Shang-Chi · Eternals · Hawkeye · Moon Knight · Ms. Marvel · What If…?"]
        B5["Spider-Man: No Way Home<br/>ดูแถว Sony Spider-Man ก่อน"]
        B6["Doctor Strange 2 ✔<br/>ดูแล้ว · จุดเริ่มเข้า MCU"]
        B7["Thor: L&T · Wakanda Forever"]
        B1 --> B2 --> B3 -.-> B4 -.-> B5 --> B6 --> B7
    end

    subgraph S3["Phase 5 (2023–25) — Kang, TVA และจักรวาล Fox"]
        direction LR
        C1["Ant-Man: Quantumania<br/>Kang ตัวร้ายหลัก"]
        C2["Loki ซีซัน 2"]
        C3["Phase 5 เสริม<br/>Guardians 3 · The Marvels · Secret Invasion · Echo · Agatha All Along"]
        C4["Deadpool & Wolverine<br/>TVA + จักรวาล Fox ชนกัน"]
        C5["Captain America: Brave New World"]
        C6["Thunderbolts (2025)"]
        C7["Phase 5 เสริม 2<br/>Ironheart · Daredevil: Born Again S1"]
        C1 --> C2 -.-> C3 -.-> C4 --> C5 --> C6 -.-> C7
    end

    subgraph S4["Phase 6 (2025–26) — มุ่งสู่ Doomsday และ Secret Wars"]
        direction LR
        D1["The Fantastic Four: First Steps<br/>Doom เริ่มโผล่"]
        D2["Eyes of Wakanda · Wonder Man"]
        D3["Daredevil BA S2 · Punisher"]
        D4["VisionQuest<br/>สื่อรายงานว่าไม่เชื่อม Doomsday"]
        D5["Spider-Man: Brand New Day<br/>ข่าวลือว่าโผล่ใน Secret Wars"]
        D6["Avengers: Doomsday<br/>18 ธ.ค. 2026"]
        D7["Avengers: Secret Wars<br/>17 ธ.ค. 2027 · เป้าหมาย"]
        D1 -.-> D2 -.-> D3 -.-> D4 -.-> D5 -.-> D6 --> D7
    end

    subgraph S5["จักรวาลอื่นที่ถูกดึงเข้ามา"]
        direction LR
        X1["X-Men (2000) · X2"] --> X2["The Last Stand · Origins: Wolverine"] --> X3["First Class · The Wolverine · DoFP"] --> X4["Apocalypse · Dark Phoenix · Logan"] --> X5["Deadpool 1–2 · New Mutants"]
        P1["Raimi Spider-Man 1–3"] --> P2["Amazing Spider-Man 1–2"] -.-> P3["Spider-Verse: Into · Across"]
        N1["Netflix: Daredevil · Jessica Jones · Punisher"]
    end

    A7 --> B1
    B7 --> C1
    C7 -.-> D1
    X5 -- "X-Men กลับมาใน Doomsday" --> D6
    P2 --> B5
    P2 --> D5
    N1 -.-> C7

    classDef main fill:#cfe3ff,stroke:#3b6fb6,color:#111
    classDef extra fill:#e6e6e6,stroke:#888,color:#111
    classDef other fill:#ffd9b3,stroke:#d07a2a,color:#111
    classDef goal fill:#fff1a8,stroke:#c9a400,color:#111
    class A1,A2,A3,A4,A5,A6,A7,B1,B2,B3,B5,B6,B7,C1,C2,C4,C5,C6,D1 main
    class B4,C3,C7,D2,D3,D4,D5,P3,N1 extra
    class X1,X2,X3,X4,X5,P1,P2 other
    class D6,D7 goal
```

## เช็กลิสต์การดู

### ภาค 1 · Infinity Saga (2008–2019)
- [ ] Phase 1: Iron Man · Hulk · Iron Man 2 · Thor · Captain America: The First Avenger
- [ ] The Avengers (2012)
- [ ] Phase 2: Iron Man 3 · Thor 2 · Winter Soldier · Guardians 1 และ 2
- [ ] Age of Ultron · Ant-Man · Civil War
- [ ] Doctor Strange · Black Panther · Homecoming · Ragnarok
- [ ] Infinity War · Ant-Man & Wasp · Captain Marvel
- [ ] Endgame · Far From Home

### ภาค 2 · Phase 4 (2021–22)
- [ ] WandaVision
- [ ] Falcon & Winter Soldier
- [ ] Loki ซีซัน 1
- [ ] *(เสริม)* Black Widow · Shang-Chi · Eternals · Hawkeye · Moon Knight · Ms. Marvel · What If…?
- [ ] Spider-Man: No Way Home *(ดู Sony Spider-Man ก่อน)*
- [ ] Doctor Strange in the Multiverse of Madness
- [ ] Thor: Love and Thunder · Wakanda Forever

### Phase 5 (2023–25)
- [ ] Ant-Man and the Wasp: Quantumania
- [ ] Loki ซีซัน 2
- [ ] *(เสริม)* Guardians 3 · The Marvels · Secret Invasion · Echo · Agatha All Along
- [ ] Deadpool & Wolverine
- [ ] Captain America: Brave New World
- [ ] Thunderbolts
- [ ] *(เสริม)* Ironheart · Daredevil: Born Again ซีซัน 1

### Phase 6 (2025–26)
- [ ] The Fantastic Four: First Steps
- [ ] *(เสริม)* Eyes of Wakanda · Wonder Man
- [ ] *(เสริม)* Daredevil: Born Again ซีซัน 2 · Punisher
- [ ] *(เสริม)* VisionQuest
- [ ] *(เสริม)* Spider-Man: Brand New Day
- [ ] **Avengers: Doomsday** — 18 ธ.ค. 2026
- [ ] **Avengers: Secret Wars** — 17 ธ.ค. 2027 🎯

### จักรวาลอื่น — ดูก่อน Secret Wars
**Fox X-Men (2000–2020)**
- [ ] X-Men (2000) · X2
- [ ] The Last Stand · X-Men Origins: Wolverine
- [ ] First Class · The Wolverine · Days of Future Past
- [ ] Apocalypse · Dark Phoenix · Logan
- [ ] Deadpool 1–2 · New Mutants

**Sony Spider-Man** — ไปบรรจบที่ No Way Home และ Brand New Day ดูก่อนสองเรื่องนั้น
- [ ] Raimi: Spider-Man 1–3 (Tobey Maguire)
- [ ] The Amazing Spider-Man 1–2 (Andrew Garfield)
- [ ] *(เสริม)* Spider-Verse: Into · Across (Miles Morales)

**Netflix** *(เสริม ดูก่อน Born Again)*
- [ ] Daredevil · Jessica Jones · The Punisher
