---
layout: post
title: "Multimeter එකකින් MOSFET එකක් පරීක්ෂා කරන්නේ කොහොමද"
date: 2026-12-22
description: >-
  Digital multimeter එකක් භාවිතා කර, power OFF කර ඇති පසු MOSFET එකක් short,
  open සහ damage ලෙස පරීක්ෂා කරන Sinhala guide එකක්.
image: /assets/img/posts/mosfet-check-multimeter.jpeg
categories: [blog]
tags: [MOSFET, multimeter, mobile repair, electronics]
redirect_from:
  - /posts/Check_MOSFET_Using_Multimeter/
---

MOSFET එකක් වැඩ කරන්නේද නැද්ද යන්න multimeter එකකින් ඉක්මනින් පරීක්ෂා කළ හැකිය. මෙය ටෙක්නීශියන්ල විදියට බොහෝ ප්‍රයෝජනවත් වන ක්‍රමයකි.

මෙම පරීක්ෂාව වඩාත් විශ්වාසදායී වන්නේ MOSFET එකක් circuit එකෙන් ඉවත් කර පරීක්ශා කිරීමෙනි.

![MOSFET ගුණාත්මකභාවය multimeter එකකින් පරීක්ෂා කිරීම](assets/img/posts/mosfet-check-multimeter.jpeg)

## පරීක්ෂාවට කලින් ආරක්ෂාව

- Power supply එකෙන් board එක unplug කරන්න.
- Battery, මේන් capacitor සහ energy stored circuits discharge කරගන්න (ෆිලමන්ට් බල්බ් එකක්නම් හොදයි ශෝර්ට් කරනවට වඩා).
- MOSFET එක board එකෙහි තිබේ නම් හැකිනම් ගලවගන්න.

> ⚠️ **වැදගත්:** Multimeter diode mode එකෙන් මොස්ෆෙට් එක සම්බන්ධ මුලු පාත් එකේම components නිසා reading වැරදි විය හැකිය.

## MOSFET pin identification

Most common TO-220 සහ MOSFET package එකක **G - Gate, D - Drain, S - Source** ලෙස identify කරන්න.

| Terminal | Sinhala description |
|---|---|
| G (Gate) | MOSFET ON/OFF කරන control pin |
| D (Drain) | Current output/input terminal |
| S (Source) | Current return terminal |

Package එක අනුව pin order එක වෙනස් විය හැකිය. හැකි සෑම විටම datasheet හෝ marking diagram check කරන්න.
සමහර වෙලාවලදී මොස්ෆෙට් වගේම TRIAC (a bidirectional AC switch) තියෙන්නත් පුලුවන්. සැලකිලිමත් වෙන්න.

## N-channel MOSFET එකක් Drain සහ Source පරීක්ෂා කිරීම

මෙය භාවිතා කරන්නේ classic N-channel MOSFET එකක් circuit එකෙන් ගලවා ඉවත් කළ පසුයි.

1. Multimeter එක **diode / continuity mode** එකට set කරන්න.
2. Meter probe දෙක පහත ආකාරයට test කරන්න:
   - Red probe: **Source (S)**
   - Black probe: **Drain (D)**
3. Reading නරඹන්න.

### හොඳ MOSFET එකක්

N-channel MOSFET එකක Drain–Source අතර diode එකක් ඇති නිසා, one direction probe වලට diode reading එකක් දී, reverse direction probe වලට **OL / open** ලෙස පෙන්විය හැකිය.

පසුව Gate එකට කුඩා charge එකක් ලබා දෙන්න:

- Red/positive probe: **Source**
- Black/negative probe: **Drain**
- තත්පරයක් කල් Gate probe එකව **Gate** terminal එකට ටයිප් කරන්න.
- Drain–Source probes එකම ගෙන source/drain අතර **low resistance** reading එකක් දැකිය හැකිය.

මෙම Gate charge effect එක පරාසයකින් පාවිච්චි කරන්නේ N-channel enhancement MOSFET සඳහා පමණි. P-channel MOSFET වල polarity වෙනස් වේ.

### ශෝර්ට් වූ MOSFET එකක්

Drain සහ Source probe දෙකට යාමට තිබුණු direction දෙකටම low resistance / beep එන්නේ නම් ඒ MOSFET එක **shorted** විය හැකිය.

### Open / damaged MOSFET එකක්

Drain–Source දෙපැත්තෙන්ම **OL / open** පමණක් ලැබේ නම්, MOSFET එක internal open circuit එකක් හෝ broken terminal එකක් තිබිය හැකිය.

## Gate, Drain සහ Source පරීක්ෂා කිරීම

Terminal pairs පරීක්ෂා කිරීමෙන් obvious damage easily identify කළ හැකිය:

- Gate–Source
- Gate–Drain
- Drain–Source

MOSFET එක බෝඩ් එකෙන් ඉවත් කර, **discharge කිරීමෙන් පසුව** resistance mode එකෙහි යම් pair එකකට low resistance හෝ continuity beep එකක් තිබේ නම්, ඒ යුගලය shorted විය හැකිය.

> MOSFET internal oxide layer හා body diode නිසා, Gate–Source යුගලය readings එකක් දී, Drain–Source reading body diode මඟින් වෙනස් විය හැකිය. Datasheet හා exact MOSFET type එක නැතුව reading එක මගින් නිගමනවලට එලබීම නුවණට හුරු නැත.

## Reading interpret කරන්නේ කෙසේද

| Drain–Source result | Interpretation |
|---|---|
| One direction OL, other direction OL/diode reading | ඉතින් normal-looking, නමුත් වැඩියෙන් පරීක්ෂා කිරීම අවශ්‍ය වේ |
| Both directions near 0 Ω / beep | Drain–Source short – replace MOSFET |
| Both directions OL and Gate charge ON/OFF නොවේ | Open, weak හෝ damaged MOSFET |
| Gate with Source or Drain short | Gate damage – replace MOSFET |

මෙය **final diagnosis** නොවේ. Body diode, transistor type, component damage සහ meter capabilities reading එක වෙනස් කළ හැකිය.

## Result එකක් පමණක් ප්‍රමාණවත්ද?

Multimeter basic short/open test එක හොඳ පෙරගාමියක් වුවත්, සියලු MOSFET faults detect නොකරන්න.

සම්පූර්ණ test සඳහා:

- Exact MOSFET type සහ pinout datasheet එකෙන් confirm කරන්න.
- MOSFET එක circuit එකෙන් ඉවත් කරන්න.
- Gate threshold voltage, leakage current සහ switching behavior වේ.
- High voltage electronics පරීක්ෂා කරන්න නම් isolation සහ safe test equipment භාවිතා කරන්න.
- Threshold/switching problems සඳහා component tester, curve tracer හෝ PCB circuit test කිරීම වඩාත් නිවැරදි වේ.

Multimeter එකෙන් short circuit, open circuit සහ obvious gate damage ඉක්මනින් හඳුනාගත හැකිය. Beep or near-zero reading Drain–Source හෝ Gate pair එකක පෙනේ නම්, ඒ MOSFET එක replacement candidate එකක් ලෙස සලකන්න.
