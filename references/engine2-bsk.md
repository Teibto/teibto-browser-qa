# Engine หลัก — BrowserSkill (`bsk`): วิธีใช้จริง ตัวเลข และกับดัก

ไฟล์นี้เป็นของ `bsk` เท่านั้น. เงื่อนไขว่า **ใช้ได้เมื่อใด** อยู่ที่ `docs/BROWSER-AGENT-STANDARD.md` §4;
กับดักใน [`gotchas.md`](gotchas.md) เป็นของ direct CDP และไม่ได้ย้ายตามมาเอง. ทุกตัวเลขข้างล่างวัดกับ
`bsk` 0.3.0 + Chrome 152 บน Windows (เว้นแต่แถวที่ระบุรุ่นอื่น) และมีแถวใน `docs/CLAIMS-AUDIT.md` — ขยับรุ่นแล้วต้องวัดใหม่.
runner **ไม่ตรวจคู่เวอร์ชัน daemon/extension** (#169): ทั้งสองฝั่งอัปเดตตัวเอง และ `bsk` ปฏิเสธ peer
ที่ใช้ร่วมกันไม่ได้อยู่แล้ว (extension เตะ daemon ที่ต่ำกว่า `min_compatible_protocol` จึงไม่ปรากฏใน `bsk browsers`)
browser ที่เชื่อมอยู่ = ใช้ได้ แม้ `version_skew=true` (เช่น daemon 0.4.0 / extension 0.4.1 ซึ่ง `bsk status` บอก "still usable").
คู่ที่เคย qualify ด้วยมือ: **0.3.0/0.3.0**, **0.3.2/0.3.2**, **0.3.2/0.3.3** (#163), **0.3.3/0.3.3** (#165),
**0.4.0/0.4.0** (#167, protocol `1.7` — ดูหัวข้อ 0.4.0 ด้านล่าง).
คู่ 0.3.2/0.3.3 ผ่าน native dialog 20 รอบ, runner read/confirm และ shared-session 6 flows
(3 workers × 2 รอบ), screenshot ownership 12/12 เมื่อ 2026-10-16; ดู `self-test/README.md`
และ `qa/issue163/qualification.json`. ไม่ใช่ original contention matrix 10 กรณี (ไม่ทดสอบทำลาย shared session). คู่เดิมคง contract ที่ตรวจแล้ว ไม่บังคับ field ที่รุ่นเดิมไม่รายงาน.
`session_ready.bsk_versions` และรายงานเก็บ daemon, extension, protocol ทั้งสองฝั่ง และ version skew;
`version` เดิมยังเป็น daemon version เพื่อไม่เปลี่ยน consumer contract. CLI version ไม่ได้อนุมานจาก daemon:
บันทึก `bsk --version` แยกใน live qualification.

คู่ 0.3.3/0.3.3 ผ่าน native dialog 100 checks และ runner 8 flows (read/confirm +
3 workers × 2 รอบ, screenshot ownership 12/12) บน shared session ปัจจุบันเมื่อ 2026-10-18.
ทดสอบ runner ชุดเดียวกันก่อน native dialogs ก็ผ่านครบ. ดู `qa/issue165/qualification.json`
ใน source repository และ `self-test/README.md`. รอบก่อนหน้าบน session ที่หมดอายุภายหลังเคยพบ
input outcome unknown และ RPC timeout; เก็บเป็น FAIL ในหลักฐาน ไม่อ้างว่าแก้ transport ของ upstream.
เมื่อเกิดอาการนี้ต้องตรวจผล action ก่อน ไม่คลิกซ้ำ ไม่ restart daemon หรือเปลี่ยน session ที่ยังมีคนใช้.
ใช้ `bsk-shared.py ensure` เมื่อ coordinator ตรวจว่า session เดิมหมดอายุจริงเท่านั้น.

### bsk 0.4.0 (protocol 1.7) — สิ่งที่เปลี่ยนและ runner รับมือแล้ว (#167)

ถอยกลับ 0.3.x ไม่ได้:
extension 0.4.0 (อัปเดตเองจาก Web Store) เตะ daemon ที่ protocol ต่ำกว่า 1.6 ออก
(`kicked: local protocol 1.3 is below peer min_compatible_protocol 1.6` ใน `bsk logs`).
โค้ดทุกตัวในแพ็กเกจนี้ส่งคำสั่งผ่าน `scripts/bsk_coop.py` อยู่แล้ว ส่วนสคริปต์ที่เรียก `bsk` ตรงต้องทำตามตารางนี้เอง.

| สิ่งที่เปลี่ยน (วัดกับ 0.4.0 · Chrome 156 · Windows · 2026-10-31) | ผลต่อการใช้งาน |
|---|---|
| ทุก page action (`navigate` ครั้งที่สองเป็นต้นไป, `evaluate`, `click`, `fill`, `select`, `press`, `tab close`) ต้องมี `--context <id>` จาก `bsk cooperate sync --tab-id <tab>` ล่าสุด และ context ใช้ได้ **ครั้งเดียว**. ไม่มี context จะถูกปฏิเสธด้วย `reason: cooperation_sync_required`, `effect_state: none` | sync ก่อน action ทุกครั้ง ใน lease เดียวกับ action. คำสั่งที่อ่านอย่างเดียว (`snapshot`, `screenshot`, `console`, `tab create/list/select`) ไม่ต้องใช้ context. ถ้าถูกปฏิเสธด้วย `effect_state: none` แปลว่า action ยังไม่ได้ส่ง ให้ `cooperate wait` แล้ว sync และส่งใหม่ได้ (runner ทำสูงสุด 3 ครั้ง ถ้ายังไม่ผ่านจะล้มด้วย `BSK_COOPERATION_HOLD`) |
| **0.4.2 / protocol 1.8** (Chromium 156 · Linux arm64 · 2026-11-08, #172): นอกจาก `--context` ทุก page action ต้องมี `--observation <observation_id>` (ตัว top-level ของ reply จาก sync ครั้งเดียวกัน ใช้ได้ครั้งเดียว) ไม่งั้นได้ `This action requires an unused strict observation from cooperate sync` · การปฏิเสธก่อน dispatch ใช้ `reason: control_context_invalid` เช่น `Page interaction coverage changed; wait and synchronize` · `bsk fill` ไม่ยิง event ที่ฟอร์มฟัง ปุ่ม `#login-submit` ของ NetSuite จึงยัง disabled · `tab close` รับ tab id เป็น positional | `scripts/bsk_coop.py` แนบ `--observation` เองเมื่อ CLI รองรับ (0.4.0 ได้แค่ `--context`) และรอแล้วส่งใหม่เมื่อเป็น `control_context_invalid` + `effect_state: none` · login gate ยิง `input`/`change` แล้วรอปุ่มพร้อม (≤15 s) ก่อนกดครั้งเดียว |
| `cooperate sync` บน `about:blank` ล้มด้วย `Receiving end does not exist` และบน tab พื้นหลังบางครั้งได้ `A page frame is not responding` | ใช้ `--settle` (bsk รอแล้ว sync ใหม่เอง โดยไม่ส่ง action ซ้ำ). ถ้า sync ไม่ได้ context ให้ส่ง action ไปโดยไม่มี context แล้วให้ daemon เป็นคนตัดสิน · `navigate` ครั้งแรกจาก `about:blank` ไม่ต้องใช้ context · `tab create` เองก็ถูกปฏิเสธก่อน dispatch ได้เมื่อ frame ของ task tab ไม่ตอบ จึงรอแล้วส่งใหม่ได้เช่นกัน · อาการนี้ค้างได้เกินชั่วโมงเมื่อ lane อื่นขับ tab จำนวนมาก (~20) ใน session เดียวกัน (`cooperation_sync_required`, "A page frame is not responding"): `bsk cooperate --session S --timeout-ms 25000 sync --settle` ล้างได้แค่ชั่วครู่ จึงให้สร้าง tab ของตัวเองในลูป `sync --settle` → `tab create` (~6 ครั้ง ห่างกันไม่กี่วินาที) **นอก** driver แล้วส่ง tab id ให้ driver ใช้ (`bsk_coop.dispatch` ไม่ retry `tab create`) · ห้ามหยุด session หรือปิด tab ของ lane อื่น (2026-12-02 · TEIBOS ERP lane · `verified`; สาเหตุจาก lane ข้างเคียง `inferred`) |
| native dialog ไม่ถูก accept อัตโนมัติแล้ว: action ถูกพักไว้และคืน `dialog_pending` (exit 6) พร้อม `data.dialog.id` และ `data.operation_id` | ห้ามส่ง action ซ้ำ. ตัดสินด้วย `bsk dialog accept\|dismiss <id>` แล้วเก็บผลเดิมด้วย `bsk operation await <op>`. runner ตัดสินตาม `--dialog` (`safe`/`dismiss` = dismiss confirm/prompt/beforeunload, alert = accept). ถ้าไม่ตัดสินภายใน 60 วินาที bsk จะปฏิเสธ modal เองและ session จะค้างรอจนถึงตอนนั้น |
| หลังตัดสิน dialog แล้ว `operation await` อาจได้ `state: failed` + `Page interaction coverage changed` (`effect_state: unknown`) ทั้งที่ click ไปถึงหน้าเว็บแล้ว | dialog เป็นหลักฐานว่า action ทำงานไปแล้ว runner จึงไปต่อที่ assertion ของ step โดยไม่ส่งซ้ำ |
| **บั๊ก upstream:** click ของ agent เองถูก revoke ด้วย `User activity revoked this action` (`effect_state: unknown`) ราว 17–30% ของ click. `cooperate status` แสดง `pointerdown` ที่ bsk เองคาดไว้ แต่ประทับเวลาไว้ก่อนช่วงที่คาดราว 0.4 ms. ไม่เกี่ยวกับคน: เกิดทั้งที่เครื่อง idle 45–113 วินาที | probe 30 click: click ที่ถูก revoke ทั้ง 5 ครั้งส่ง pointerdown/up/click ถึงหน้าเว็บครบครั้งเดียว. runner รับกรณีนี้ **เฉพาะเมื่อ** ทุก activity เป็น event ชนิดเดียวกับที่ bsk คาดไว้ และห่างจากช่วงที่คาดไม่เกิน 5 ms. รับแล้วไม่ส่งซ้ำ และบันทึกไว้ใน `run_done.session_sharing.self_revocations`. กรณีอื่นยังเป็น `BSK_EFFECT_UNKNOWN` ตามเดิม |
| click ที่หน้าเว็บเปลี่ยน DOM ทันที บางครั้งได้ `The action's observed content changed; synchronize and replan` แบบ effect unknown (1 ใน 24 flow ของ qualification ตอนรัน 3 workers พร้อมกัน) | ยังเป็น `BSK_EFFECT_UNKNOWN` ห้ามสั่งซ้ำ ให้ดูหน้าเว็บก่อน. runner ไม่เดาให้ เพราะไม่มีหลักฐาน attribution แบบกรณีข้างบน |
| `IPC read timed out` / `daemon IPC probe timed out after 500ms` เกิดเป็นพัก ๆ ทั้งที่ daemon PID เดิมยังอยู่ | เป็นอาการชั่วคราว ให้ลองคำสั่งอ่านอย่างเดียวใหม่ภายหลัง ห้าม restart daemon |
| **0.5.0 · หน้าที่ re-render ทุกไม่กี่วินาที** (live board ที่ใช้ SSE · Chrome 157 · 2026-11-20, #182): `evaluate` ถูกปฏิเสธด้วย `this action needs an explicit current observation` เพราะ observation หมดอายุก่อนจะใช้ · ใส่ `--unverified` พร้อม `--observation` (ตามที่ `bsk_coop.context_args()` คืนบน protocol 1.8) ได้ `invalid command parameters … omit --expect, --observation and --depends-on` · `evaluate` รันใน **isolated world** ตัวแปร `let`/`const` ระดับบนของหน้าจึงเป็น `ReferenceError` ทั้งที่หน้าเว็บไม่ได้พัง | ใช้ `evaluate --unverified --context <ctx>` (ส่งแค่ `context_args(run)[:2]`) เฉพาะ tab ของตัวเอง และให้ script ตรวจเงื่อนไขของตัวเองแล้ว throw · ต้องเรียก global ของหน้า: ฉีด `<script>` (CSP ต้องยอม inline) ที่เขียน `JSON.stringify(ผล)` ลง `data-*` attribute บน `<html>` แล้ว poll อ่าน · Chrome log ทุก `fetch` ที่ได้ 4xx เป็น console error เทสที่ตั้งใจส่งคำขอผิดจึงต้องกรองบรรทัดของตัวเองก่อนตรวจ console · ตัวอย่างใช้งานจริง: teibto-superagent `tests/e2e_bsk.py` (58 checks) |

## การเลือก engine และการอัปเดต

BrowserSkill เป็นค่าเริ่มต้นสำหรับ interactive QA รวม NetSuite เมื่อเจ้าของเครื่องเลือกใช้.
คำสั่งเก่าที่บังคับ `cdp.py` ไม่ใช่เหตุผลให้สลับ engine; ใช้ CDP เฉพาะ capability ที่ตาราง
engine ระบุหรือเมื่อผู้ใช้เลือก. สำหรับ NetSuite อ่าน §3 และ §6 ก่อนเปลี่ยนข้อมูล:
ตรวจ account/environment/role, ติดตั้ง dialog guard และยืนยันผล save จากแหล่งอิสระ.
เข้า NetSuite ผ่านด่าน login ตัวเดียวเสมอ (§6.9): ใช้ session เดิม → credential ใน `.env` ของโปรเจกต์ →
รอคน login ใน tab เดิม. ไม่เปิด profile ใหม่ ไม่เรียก CDP login และไม่กรอก credential เอง.
ห้ามรบกวนงาน CDP ที่ยังรันอยู่ระหว่างย้าย.

อัปเดตแพ็กเกจ `teibto-browser-qa` จาก commit ที่ตรวจสอบแล้วของ `main` เมื่อต้องการ fixes
ที่ใหม่กว่า release. ติดตั้งทั้ง `SKILL.md`, references, scripts, examples และ schemas พร้อมกัน;
การคัดลอกเฉพาะ SKILL.md ทำให้คำสั่งเรียก runtime ที่ยังเก่า. เก็บ SHA ของแหล่งที่ติดตั้ง.
แยกเวอร์ชันแพ็กเกจนี้ออกจาก `bsk` CLI/extension ซึ่ง runner ตรวจคู่เวอร์ชันและ protocol ตาม contract ด้านบน.

## 1. ตั้งเครื่อง (ครั้งเดียว)

1. ติดตั้ง CLI: รัน `install.ps1` ของ upstream (`BSK_VERSION=0.4.0` คือรุ่นล่าสุดที่ qualify ด้วยมือ;
   daemon รัน `bsk update` เองเป็นระยะ และ runner ไม่หยุดเพราะรุ่นเปลี่ยน — #169)
   · รุ่นใหม่ที่เปลี่ยนพฤติกรรมจะโผล่เป็น typed failure ตอนรัน ให้ตรวจด้วย `dialog-test.sh` (นโยบายตรง), `runner-test.sh` และ `contention-matrix.py`
   · extension ของโปรไฟล์ทดสอบอัปเดตจาก Web Store แต่ใช้ผลหลังปิด-เปิด Chrome โปรไฟล์นั้น — ดูรุ่นด้วย `bsk browsers --json`
2. เจ้าของ browser ลง extension เองแล้วเปิดสวิตช์ connection ใน popup; agent ไม่ลง extension ให้
3. ให้ host เป็นคน start daemon (`bsk daemon start --foreground` ใน terminal ที่เปิดค้าง)
4. ทุกคำสั่งจาก agent/สคริปต์: `BSK_AUTO_START=0` + `timeout` + เขียน output ลงไฟล์ **ห้าม pipe** —
   `bsk doctor | tail` ที่ auto-start daemon เคยค้างไม่จบเพราะ daemon ถือ pipe ของ shell ไว้ (เห็นครั้งเดียว · `inferred`)
5. เชื่อมหลาย browser ได้ แต่ต้องเลือกเองเสมอ: `--bsk-browser <instance_id>` / `ENGINE2_BROWSER` — ดู id จาก
   `bsk browsers --json`. แยก **profile ทดสอบ** (ไว้รัน fixture ที่เปิด dialog จริง) ออกจาก **browser ที่คนใช้ทำงาน**

### 1.1 หนึ่ง Agent Window ต่อหนึ่งงาน — และหนึ่ง tab ต่อหนึ่ง process

ทุก `bsk session start` เปิด Agent Window ใหม่หนึ่งบานบนจอของเจ้าของ browser. สคริปต์ที่ start session ของตัวเอง
คูณด้วยจำนวน agent = หน้าต่างเด้งหลายสิบบาน และเจ้าของ browser จะปิดมัน (ดู §4 — เกิดแล้ว 2 ครั้ง).

```bash
# ขอ Agent Window ที่ใช้ร่วมกันของเครื่องนี้ — มีอยู่แล้วก็ได้ตัวเดิม ไม่มีก็เปิดให้ครั้งเดียว
SID=$(python scripts/bsk-shared.py ensure)            # --browser <instance> เมื่อเชื่อมหลายตัว
python scripts/flow-runner.py --flow f.yaml --out runs/a --bsk-session "$SID"   # หรือ TEIBTO_BSK_SESSION=$SID
export NSBSK_SESSION="$SID"                           # harness ตัวอย่าง examples/nsbsk.py ใช้ตัวแปรนี้

python scripts/bsk-shared.py status                   # registry ชี้ session ไหน ยังอยู่ไหม
python scripts/bsk-shared.py release                  # เจ้าของงานปิดตอนจบ; ผู้ที่ attach ไม่ต้องทำอะไร
```

`ensure` ยึด lease ต่อ browser instance ระหว่างตัดสินใจ สี่ process ที่เรียกพร้อมกันจึงได้ id เดียวกันและ
เปิดหน้าต่างครั้งเดียว. registry อยู่ที่ `~/.teibto/bsk-sessions/<instance>.json` (override ด้วย
`TEIBTO_BSK_SESSION_ROOT`) เก็บแค่ id/เจ้าของ/เวลา ไม่มี cookie หรือ token. daemon เองก็เก็บ session ที่ทิ้งไว้
เฉย ๆ ด้วย (`idle session stopped` — เห็น 6 ครั้งใน 90 นาทีบนเครื่อง dev) `ensure` จึงตรวจกับ `bsk status`
ทุกครั้งก่อนคืน id เดิม · การหยุดนี้**ปิด Agent Window ทั้งบาน** — หน้าที่เปิดค้างไว้ให้ผู้ใช้ดู (demo) หายภายในราว 10–15 นาที
ต้องรัน read-only ping (`bsk evaluate … document.title` ทุก 90 วินาที) เป็น background ไว้จนผู้ใช้สั่งปิด (bsk 0.3.1 · 2026-09-29 · `verified`)

การชนกันของหลาย agent มีสามชั้น และแก้คนละที่ (วัดกับ bsk 0.3.0 + Chrome 152 · #112):

| ข้อเท็จจริงที่วัดได้ | ผลต่อการใช้งาน |
|---|---|
| session ของ `bsk` รับ **ทีละคำสั่ง** — คำสั่งที่สองที่เข้ามาพร้อมกันถูกปฏิเสธใน ~30–180 ms ด้วย `exit_code 4` + `data.reason: "session_busy"` | ทุก process ที่ใช้ session ร่วมกันต้องผลัดกัน: `scripts/bsk_lease.py` เป็น lease ข้าม process ต่อ session id (`%TEMP%/teibto-bsk-lease/<sid>.lease`) ที่ runner และ `nsbsk.py` ใช้ร่วมกัน |
| คำสั่งที่ถูกปฏิเสธด้วย `session_busy` **ยังไม่ถูก dispatch** — `click` ที่โดนปฏิเสธไม่เปลี่ยนหน้าเว็บเลย (idle → idle) ส่วน click เดียวกันตอนว่างเปลี่ยนเป็น `act-clicked` | รอแล้วส่งใหม่ได้ปลอดภัยแม้เป็นคำสั่งที่เปลี่ยน state; runner รอสูงสุด 30 วินาทีก่อนล้มด้วย `BSK_SESSION_BUSY` |
| คนละ session บน browser เดียวกัน **ทำงานขนานกันได้จริง** (คำสั่ง 1.5 s สองตัว เสร็จใน 1.57 s) | การชนเกิดเฉพาะ *ภายใน* session เดียวกัน; lease จึงล็อกต่อ session ไม่ใช่ต่อ browser |
| คำสั่งที่ไม่ส่ง `--tab-id` ยิงไปที่ **active tab ของ session** และ peer เปลี่ยน active tab ได้ด้วย `tab create` (default = focus) หรือ `tab select` | ทุก process ต้องสร้าง tab ของตัวเองแล้ว pin: `tab create --no-active --url about:blank` แล้วส่ง `--tab-id` ทุกคำสั่งที่เป็น tab-scoped. พิสูจน์แล้ว: worker ที่ไม่ pin ถูก peer ลากไปหน้าอื่น (`?w=A-unpinned` → `?w=C-peer-new-tab`) ส่วน worker ที่ pin อยู่ที่หน้าเดิม |
| tab ที่สร้างโดยไม่ระบุ URL อยู่ที่ `chrome://newtab/` และขับไม่ได้ (`Cannot access a chrome:// URL`) | สร้างด้วย `tab create --no-active --url about:blank` · **ห้าม navigate ไปหน้า `chrome://` ใด ๆ** (เช่น `chrome://version`) ใน Agent Window: หลังจากนั้นทุก action ของ session แม้แต่ `tab create`/`tab close` ล้มด้วย `permission_denied: Page frames cannot be observed (chrome:)` และที่เห็นว่ากู้ได้มีแค่หยุด session นั้น ซึ่งทำได้เฉพาะ session ของตัวเองที่ไม่มี lane อื่นใช้ (2026-12-01 · TEIBOS ERP lane · `verified`) |
| `screenshot` ถ่ายได้เฉพาะ tab ที่ **active** — tab พื้นหลังตอบ `invalid_params` (`tab <id> is not active; screenshot can only capture the visible tab`; แบบ `--full-page` ว่า `Select the target tab before capturing a full-page screenshot`) | ก่อนถ่ายต้อง `tab select` tab ของตัวเอง แล้วถ่ายใน **lease เดียวกัน** ไม่งั้น peer ที่ select tab ของมันแทรกกลางได้ — runner ทำให้แล้ว (#118); คำสั่งอื่นบน tab พื้นหลัง (`navigate`/`evaluate`/`click`/`console`) ทำงานปกติ |
| trusted click ลงใน tab ที่ซ่อนอยู่ (`visibilityState: hidden`) ได้ 9/9 แต่ใช้ 0.4–3.5 s | ใช้ tab พื้นหลังได้; timer/`requestAnimationFrame` ใน tab ที่ซ่อนถูก throttle (`gotchas.md` §18) — wait ช้าลง และหน้าที่ render ด้วย rAF อาจไม่ขึ้น |
| `bsk` ไม่มีคำสั่งย้ายหรือย่อหน้าต่าง (มีแค่ `window resize`) | ถ้าไม่ต้องการให้อะไรเด้งบนจอของคนเลย ต้องใช้ profile เฉพาะงาน + user ของ automation (§7) |

ราคาที่จ่าย: throughput รวมลดลงเพราะผลัดกัน — flow-runner สองตัวบน session เดียวกัน (flow 3 step บนหน้า loopback)
ผ่านทั้งคู่ใน 2.6 วินาที โดยตัวที่มาทีหลังรอ lease 985 ms และเจอ `session_busy` 0 ครั้ง. ตัวเลขนี้อยู่ใน
`run_done.session_sharing` ของทุก run: `lease_wait_ms` คือเวลาที่รอคิว, `busy_waits` > 0 แปลว่ามีใครขับ session
เดียวกันโดยไม่ถือ lease.

สคริปต์ที่ **เปิด** session เองต้องปิดเอง (`with Session(...)` / runner ปิดให้อัตโนมัติ): session ที่ค้างคือหน้าต่าง
ที่ค้างบนจอ — ตรวจด้วย `bsk session list --json` ตอนจบงาน. สคริปต์ที่ **attach** ปิดเฉพาะ tab ของตัวเอง.

### 1.2 หนึ่ง daemon ต่อหนึ่ง account ลูกค้า — แยก port และ `BSK_HOME`

§1.1 จัดการการชนกัน *ภายใน* daemon เดียว. เมื่อเปิดหลายโปรเจกต์ (หลาย account ลูกค้า) พร้อมกัน ทุกโปรเจกต์
ลงที่ daemon port 52800 ตัวเดียวและ Chrome โปรไฟล์เดียว: session ซ้อนกัน และ login NetSuite ของโปรเจกต์หนึ่ง
เตะอีกโปรเจกต์หลุด (เกิดจริง 2026-09-23 · สาเหตุเป็น `inferred` — ตรงกับแถว "login ฝั่งหนึ่งแล้วอีกฝั่งหลุด" ใน §4).
ทางแก้คือ **daemon แยกต่อ account** + **Chrome โปรไฟล์แยกต่อ account**:

```bash
python scripts/bsk-account.py ensure foodstar          # เปิด (หรือใช้ตัวเดิม) daemon ของ account · จอง port ให้ครั้งแรก
eval "$(python scripts/bsk-account.py env foodstar)"   # bash · PowerShell: env foodstar --shell pwsh | Invoke-Expression
SID=$(python scripts/bsk-shared.py ensure --browser <instance>)   # registry ของ account เองผ่าน TEIBTO_BSK_SESSION_ROOT
python scripts/bsk-account.py status                   # ทุก account: port · pid · browser ที่ต่ออยู่
```

มี daemon ที่เปิดด้วยมือไว้ก่อนแล้ว: `ensure <account> --port <P> --bsk-home <path>` รับเข้า registry และใช้ตัวที่รันอยู่ ไม่เปิดตัวที่สอง.

| ข้อเท็จจริงที่วัดได้ (bsk 0.3.1 · Chrome 153 · Windows · 2026-09-23) | ผลต่อการใช้งาน |
|---|---|
| `bsk daemon start --port <P>` ฟังที่ port นั้น · daemon คนละ `BSK_HOME` ได้ named pipe และ `daemon.lock` คนละชุด (`bsk-daemon-58b7…` กับ `bsk-daemon-19e4…`) และรันพร้อมกันได้ | ทุกคำสั่ง `bsk` ของ account ต้องมี `BSK_HOME` ตัวเดียวกับ daemon ของมัน — ขาดตัวแปรนี้คำสั่งจะไปลง daemon กลาง 52800 เงียบ ๆ |
| ส่วนเสริม BrowserSkill ต่อได้ทีละ port และเก็บค่า **Local port** ต่อ Chrome โปรไฟล์ · กด **Save port** แล้วหลุดจาก 52800 และต่อ 52810 ในวินาทีเดียวกัน (log ของสอง daemon: `browser disconnected` 14:06:49.448 → `browser connected` 14:06:49.451) | ฝั่ง browser ตั้งด้วยมือเท่านั้น — เจ้าของเครื่องเลือกโปรไฟล์ของ account (agent เปิดหน้าต่างของโปรไฟล์ที่มีอยู่แล้วให้ได้เมื่อถูกขอ แต่ไม่สร้างโปรไฟล์ใหม่ และตั้งค่าในป๊อปอัปแทนคนไม่ได้) · ตรวจผลด้วย `bsk-account.py status` ไม่ใช่เชื่อว่ากด Save แล้ว (รอบแรกที่แจ้งว่ากดแล้ว ค่าไม่ถูกบันทึก) |
| Chrome คนละโปรไฟล์ = cookie คนละชุด | login NetSuite ของแต่ละ account แยกกัน ไม่เตะกันหลุด |
| `bsk-account.py` ไม่เคยแจก port 52800 และไม่ย้าย port ของ account ที่มีอยู่แล้ว (`PORT_CONFLICT`) · daemon ที่ฟังผิด port ถูกรายงาน (`PORT_MISMATCH`) ไม่ถูกใช้ต่อ | port ของ account เปลี่ยนได้ต่อเมื่อแก้ในส่วนเสริมด้วย จึงไม่เปลี่ยนเงียบ ๆ · registry `~/.teibto/bsk-accounts.json` เก็บแค่ชื่อ port และ path |

ห้ามปิด daemon 52800 หรือ daemon ของ account อื่นจากงานของตัวเอง — มันเป็นของโปรเจกต์ที่ยังรันอยู่.

## 2. สองทางในการรัน

| ทาง | ใช้เมื่อ | ข้อจำกัด |
|---|---|---|
| `flow-runner.py` (ค่าตั้งต้นคือ `bsk`) | QA และงานเปลี่ยนข้อมูลที่ต้องได้ `run-log.jsonl` / `qa-report.md` / `shots/` | นโยบาย `--dialog` ถูกบังคับด้วยด่านในหน้าเว็บ; `destructive` ต้อง `--allow-destructive`; CSS selector เท่านั้น; ไม่มี `lens`/`netlog`/`stub`/`diff`; **ไม่มีของเทียบเท่า `--expect` และไม่มีใบเสร็จต่อ action** |
| เรียก `bsk` CLI ตรงจากสคริปต์ของงาน | งานที่เจ้าของระบบสั่งให้เปลี่ยนข้อมูลบน **sandbox** | อยู่นอกด่านของ runner ทั้งหมด — สคริปต์ต้องมีด่านของตัวเองครบตาม §3 |

## 3. ด่านขั้นต่ำของสคริปต์ที่เปลี่ยนข้อมูลผ่าน `bsk`

`bsk` 0.3.x ตอบ **accept** ให้ dialog ทุกชนิดและปิดไม่ได้ (`self-test/engine2/dialog-test.sh`). ตั้งแต่ 0.4.0 action จะค้างที่
`dialog_pending` จนกว่าจะตัดสิน (หัวข้อ 0.4.0 ข้างบน) แต่ด่านในหน้าเว็บยังเป็นด่านหลัก เพราะ dialog ที่ไม่เคยเปิดย่อมไม่ทำให้ session ค้าง. สคริปต์จึงต้อง:

1. **Identity gate ก่อนทุก save** — อ่าน account + environment จากหน้า (NetSuite: `nlapiGetContext().getCompany()` และ
   `.getEnvironment()==='SANDBOX'`) แล้วหยุดถ้าไม่ตรง. ด่านนี้จับกรณี session หลุดได้ด้วย: หน้า Log In ไม่มี `nlapiGetContext`
2. **กัน dialog ที่ระดับหน้าเว็บ** ก่อนตั้งค่าใด ๆ: แทน `window.alert`/`window.confirm` ด้วยตัวเก็บข้อความ โดย
   `confirm` **ตอบ `false`** (นโยบาย safe) และ `window.onbeforeunload=null`. dialog ที่ไม่เคยเปิด = `bsk` ไม่มีอะไรให้ accept.
   ตรวจ `dialogs` ในผลของทุกคำสั่ง — ถ้าไม่ว่างแปลว่าด่านนี้รั่ว
3. **ห้าม retry คำสั่งที่ทำซ้ำแล้วเกิดผลซ้ำ** (save, เพิ่ม line, submit). retry ได้เฉพาะ `navigate`, การอ่านค่า, screenshot
4. **session หายหลังกด save = ผลไม่ทราบ** — ห้ามกด save ซ้ำ ให้ถาม backend ว่า record เกิดหรือยัง แล้วค่อยตัดสิน.
   runner รายงานกรณีนี้เป็น `BSK_SESSION_LOST` — ครอบคลุมทั้ง `session not registered`, `session is stopping`
   และ RPC timeout ที่ตรวจแล้วว่า session หายจาก `bsk status` จริง; ถ้า **tab ของ run เอง** ถูกปิดจะเป็น
   `BSK_TAB_LOST` (ความหมายเดียวกัน: ผลของ action ล่าสุดไม่ทราบ ห้ามสั่งซ้ำ)
5. ยืนยันผลจากช่องทางที่ไม่ใช่ DOM เดิม (NetSuite: `fetch('<record>.nl?id=N&xml=T')`)

> **ไม่มีด่าน identity และไม่มีใบเสร็จบนเลนนี้ (BAS-2 / BAS-3):** `bsk` ไม่มีของเทียบเท่า `--expect`/
> `--expect-count` และไม่คืน page-state receipt ต่อ action · flow ที่ประกาศ `expect:` ถูกปฏิเสธด้วย
> `EXPECT_UNSUPPORTED_ENGINE` ตั้งแต่ก่อนเปิด session (ปล่อยให้รันต่อ = รายงานจะแสดงด่านที่ไม่เคยทำงาน) ·
> `qa-report.md` ของเลนนี้ระบุไว้บนบรรทัด `**Engine:**` เอง และ `run_start.driver_policy.identity_guard`
> / `.action_receipt` เป็น `unavailable` · run บน `bsk` จึง **อ้าง coverage ของ A1/A9 ไม่ได้**
> ข้อ 1–5 ข้างบนคือสิ่งที่ต้องทำแทน

## 4. กับดักที่เจอจริง

| อาการ | สาเหตุ | ทำอย่างไร |
|---|---|---|
| run ล้มก่อน step แรกด้วย `BSK_SESSION_BLOCKED` (เดิมคือ `BSK_COOPERATION_HOLD` ของ `bsk tab`) หรือ run ก่อนหน้าจบพร้อม warning `BSK_TAB_LEFT_OPEN` | **tab หนึ่งใน Agent Window โหลดหน้าไม่สำเร็จ** (เช่น server ปิดอยู่) bsk 0.4.0 จะปฏิเสธทุก action ใน session นั้น รวมถึง `tab create`, `tab select`, `navigate` และ `tab close` ของ tab นั้นเอง (`page_load_failed`); เปิด server ภายหลังก็ไม่หาย | runner บอก tab id และ URL ที่บล็อก ให้คน reload หรือปิด tab นั้นใน Agent Window · ถ้าไม่มีงานอื่นใช้ session ให้เจ้าของงาน `bsk-shared.py release` แล้ว `ensure` ใหม่ · ก่อนรัน fixture บน loopback ให้ตรวจว่า server ตอบแล้ว · #170 (daemon 0.4.0 / extension 0.4.2 · 2026-11-09 · `verified`) |
| ภาพของ Chrome extension หรือ `Page.captureScreenshot` ในหน้าต่าง **อื่น** ใช้เวลาราว 10 s ต่อภาพ (ปกติ < 1 s) ระหว่างรัน bsk | **Agent Window ของ bsk บังหน้าต่างนั้น** Chrome จึงไม่วาดหน้าต่างที่ถูกบัง และภาพได้มาหลังรอ frame ราว 10 s · ให้หน้าต่างนั้นขึ้นมาข้างหน้าด้วย `windows.update({focused:true})` ก็ไม่ช่วย เพราะคำสั่ง bsk ถัดไปดึง Agent Window กลับขึ้นมาบังอีก | ย่อ Agent Window ระหว่างรัน `bsk window resize --session <sid> --width 480 --height 360` แล้วคืนขนาดเดิมเมื่อจบ (อ่านขนาดเดิมจาก `outerWidth`/`outerHeight` ก่อนย่อ) · ทดลองแบบ A/B/A บน SB2: 12/12 ภาพช้า (213 s) → 0/12 (58 s) → 10/12 (154 s) · TEIBOS-AI-Workspace#1231 (bsk 0.3.2 · 2026-10-04 · `verified`) |
| `cdp_failed: Detached while handling command`, หรือ `session not registered or already stopped` กลาง run | **คนปิด Agent Window** — daemon log เขียนว่า `session removed: user closed Agent Window`. เกิด 2 ครั้งใน 12 รอบบน browser ที่เจ้าของใช้งานอยู่ ครั้งหนึ่งเกิด **หลัง** กด Save: record ถูกบันทึกจริงแต่ run รายงานว่าล้ม | อ่าน `bsk logs` ก่อนสรุปว่าเป็นบั๊ก · บอกเจ้าของ browser ก่อนรัน · งานที่ไม่มีคนเฝ้าให้ใช้ profile เฉพาะงาน + user ของ automation ไม่ใช่ browser ของคน · ทำตามด่าน 4 ของ §3 |
| login ฝั่งหนึ่งแล้วอีกฝั่งหลุด | user เดียวกัน login NetSuite สอง browser (browser ของคน กับ profile ของ `cdp.py`) เตะ session กัน เมื่อ account ไม่เปิด multiple sessions (`inferred`: เห็นทั้งสองทิศทาง ยังไม่ได้ A/B) | ทำงานฝั่ง `cdp.py` ให้จบก่อน แล้วค่อยให้คน login ฝั่ง `bsk` ครั้งเดียว · ทางแก้ถาวรคือ user แยกสำหรับ automation |
| ตั้ง customer บนฟอร์ม NetSuite แล้ว subsidiary ไม่ source | ฟอร์มยัง init ไม่จบ: `NS.form.isInited()` เป็น `true` หลัง `load` อีก ~7–10 วินาทีบนฟอร์ม Sales Order | รอ `NS.form.isInited()` ก่อนแตะฟอร์ม แล้วตั้งค่า **ครั้งเดียว** — ดีกว่าวน re-fire (§5) |
| ใส่ `&entity=<id>` ใน URL ของฟอร์มเพื่อให้ server source ให้ แล้ว item line พังด้วย `Cannot read properties of undefined (reading 'checkvalid')` | เส้นทาง prefill ทำให้ `NS.form.isInited()` เป็นจริงก่อน item machine พร้อม (ล้ม 1 ใน 2 รอบ) | **ไม่ใช้** — ประหยัดได้ ~3 วินาทีแต่แลกกับความไม่เสถียร |
| `console` ของ run แดงเพราะ favicon 404 | entry ชนิด `log` เป็นของ browser ไม่ใช่ของหน้า | adapter นับเฉพาะ `console.error` และ exception; resource ที่โหลดไม่ได้เป็นงานของ `lens netlog` ซึ่ง engine นี้ไม่มี |
| `bsk fill <sel> --value "- ข้อ 1…"` ตอบ `unexpected argument '- ' found` | ค่าที่ขึ้นต้นด้วย `-` ถูก CLI อ่านเป็น flag (บันทึกแบบ bullet ขึ้นต้นด้วย `-` เสมอ) | ใช้รูป `--value=<ค่า>` ติดกันเสมอ (เห็น 2026-09-24 · `verified`) |
| `bsk fill` ช่อง `<input type=date>` ตอบ `target element is not fillable` | fill ไม่รองรับ input ชนิดวันที่ และคีย์บอร์ดไม่ถึง inner editor ของช่องวันที่ — `click` แล้ว `press` ตัวเลข (ไม่ว่าไม่ระบุ ref, `--selector` หรือ `--ref`) ไม่ทำให้ `.value` เปลี่ยนเลย ขณะที่ input text ปกติรับตัวอักษรเดียวกันได้ | ตั้งด้วย `evaluate` แล้ว dispatch `input`+`change`: `d.value='2026-09-24';d.dispatchEvent(new Event('input',{bubbles:true}));d.dispatchEvent(new Event('change',{bubbles:true}))` แล้วอ่าน `.value` ยืนยัน (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| `bsk click --selector X` บน **tab พื้นหลัง** ตอบ `click ok … at=(x,y)` แต่ไม่มีอะไรเกิด · `document.elementFromPoint(x,y)` ที่พิกัดนั้นคือ `BROWSER-SKILL-OVERLAY` · พิกัดที่คลิก (y=257) ไม่ตรงกับ `getBoundingClientRect()` ของปุ่ม (y=341) หลัง `scrollIntoView` / layout ขยับ | พิกัดถูกคำนวณจาก layout ที่ tab พื้นหลังยังไม่วาดใหม่ · อย่าเชื่อ `click ok` | `tab select` tab ตัวเองแล้วคลิกใน lease เดียวกัน หรือถ้า handler เป็น delegated click ให้ `evaluate` เรียก `el.click()` แล้ว**ยืนยันผลจากหน้า** (สถานะ/record) ไม่ใช่จาก exit code (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| `bsk fill --session S --tab-id T "#sel" "value"` ตอบ usage error · `bsk fill --selector … value` ก็ไม่รับ | รูปแบบจริงคือ `bsk fill --value <VALUE> [TARGET]` — ค่าต้องอยู่หลัง `--value` ส่วน selector เป็น positional | `bsk fill --session S --tab-id T --value 12000249 "#filter-item-code"` → `fill ok … length=8` (bsk 0.3.1 · 2026-09-24 · `verified`) |
| `evaluate` ที่รอ promise นาน (SuiteQL บน `systemnote`) ตอบ `tool RPC timed out after 30s` | timeout ตั้งต้นของ `evaluate` คือ 30s | ใส่ `--timeout 170s` (รับ `30s`/`1m`/`1500ms`) · คิวรีเดิมจบใน ~40s (bsk 0.3.1 · 2026-09-24 · `verified`) |
| shared session ตอบ `session already has an unfinished command` สลับกับ `session not registered or already stopped` หลายรอบในงานเดียว | มี process อื่นใช้ session เดียวกันอยู่ และ Agent Window ถูกปิดระหว่างงาน | ครอบ**ทุก**คำสั่งด้วย `bsk_lease.SessionLease(sid)` · ถ้า session หาย ให้ `bsk-shared.py ensure` ใหม่ (ได้ sid ใหม่) แล้วสร้าง tab ของตัวเองใหม่ ห้าม reuse tab id เดิม (bsk 0.3.1 · 2026-09-24 · `verified`) · ถ้า `unfinished command` ค้างหลายสิบนาทีจน lease ของเรา timeout และไฟล์ lease ไม่มีเจ้าของ มักเป็น runner ของ lane อื่นที่ยิงคำสั่งติดกัน**โดยไม่ถือ lease** (session จึงไม่เคยว่าง): ติดต่อ lane นั้นถามว่าเป็นของใครและเสร็จเมื่อไร ตกลงผลัดกันใช้ แล้วแจ้งเมื่อเสร็จ · ห้าม stop session หรือ restart daemon เพื่อแทรก (2026-10-04 · TEIBOS ERP lane · `verified`) |
| `bsk fill` ช่องค้นหาของหน้า React (เช่น product search ของ Tencent Cloud console) ตอบ `fill could not verify the expected value` และ `.value` ยังว่าง | component คุมค่าเองและทิ้งค่าที่ถูกตั้งตรง ๆ | `click` ช่องนั้นแล้ว `press` ทีละตัวอักษร แล้วอ่าน `.value` ยืนยัน — contenteditable ของหน้าเดียวกัน `fill` ได้ปกติ (2026-09-24 · `verified`) |
| selector กว้างอย่าง `textarea` พิมพ์ลงช่องที่ไม่ใช่ช่องแชท แล้วปุ่มส่งเป็น disabled | panel ข้าง (เช่น Agent Builder ของ LibreChat) ถูกจำไว้ใน localStorage และเปิดค้างข้าม tab — `textarea` ตัวแรกคือช่อง Instructions | ใช้ id ของช่องจริง (`#prompt-textarea`) เสมอ (2026-09-24 · `verified`) |
| `bsk fill` ช่องพิมพ์ของ Slack (`.ql-editor` / `[data-qa="texty_input"]`): แบบ default ตอบ `the fill target changed during the action` แล้ว **ข้อความเดิมถูก wipe และค่าใหม่ไม่ลง**; แบบ `--no-clear` ตอบ `fill could not verify the expected value` แต่ค่าลงจริง | composer เป็น Quill contenteditable — รอบ "wipe ก่อนพิมพ์" ของ default ไปเปลี่ยน node/คลาส `ql-blank` ระหว่างทางจนขั้นตรวจค่าไม่ผ่าน; `observe` ไล่ tree ฝั่ง sidebar ไม่ถึง main panel จึงไม่เห็น `textbox "Message to <channel>"` | ใช้ `fill --no-clear` — **ห้ามใช้ default บนช่องที่มี draft** · เอา ref จาก `snapshot` เมื่อ `observe` ไม่เห็นช่อง · อ่านค่าจริงด้วย `evaluate` ก่อนตัดสิน ห้าม retry รัว · ส่งจาก composer ของ **ห้อง** ด้วย `press Enter` (แถวถัดไปอธิบายกรณีที่ส่งไม่ออก) (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| `fill` ลงช่อง Slack ที่ว่างอยู่แล้ว `press Enter` หรือคลิกปุ่มส่ง **ไม่ทำอะไร** (บางรอบข้อความในช่องหายเงียบ) ทั้งที่ `evaluate` อ่านข้อความกลับได้ | `fill` เขียน DOM แต่ **โมเดล (delta) ของ Quill ยังว่าง** — Enter/ปุ่มส่งอ่านจากโมเดล ไม่ใช่ DOM; อาการนี้ยังพ่วง `fill could not verify the expected value` ด้วยเหตุผลเดียวกัน | ให้ของจริงเข้าโมเดลผ่านทางของ Slack เองก่อน: `fill --no-clear @Teib` → autocomplete ขึ้น → `press Enter` → เช็ค `[data-qa="texty_input"] ts-mention` ≥ 1 → `fill --no-clear '<ข้อความ>'` → อ่าน `textContent` ให้ตรงทั้งก้อนก่อนส่ง · **อย่าตัดสินว่าส่งแล้วจาก exit 0** (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| เปิดแท็บใหม่เข้า channel แล้ว `fill` `[data-qa="texty_input"]` ตัวแรก ปรากฏว่าไปต่อท้าย **draft เดิมของ thread** (`@Teib` → `@Teib@Teib` แล้ว Enter ส่งออกไปจริง) | Slack sync draft และสถานะ thread panel ต่อผู้ใช้ — แท็บใหม่มาพร้อม panel ที่เปิดค้างและ draft เดิม จึงมี `texty_input` สองตัว (ตัวแรกอาจเป็นของ panel) | scope ให้ชัดทุกครั้ง: ช่องของห้อง = `.p-message_pane_input_inner_main [data-qa="texty_input"]`, ช่องของ thread = `[data-qa="reply_container"] [data-qa="texty_input"]`; อ่านค่าที่มีอยู่ก่อน fill (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| `press Enter` ใน reply box ของ thread ไม่ส่ง (3 ครั้ง) และ `click [data-qa="texty_send_button"]` (aria-label "Send now") ก็ไม่ส่ง ทั้งที่ข้อความอยู่ในช่องและปุ่มเป็น `aria-disabled="false"` | `inferred` — ยังไม่ได้แยกสาเหตุ (โมเดล/draft) แต่ยืนยันว่าเป็นอาการเฉพาะของช่องใน panel: composer ของห้องใน session เดียวกัน Enter ส่งได้ | อย่าใช้ reply box ของ panel เป็นทางส่ง; ตอบ/ทดสอบผ่าน composer ของห้อง หรือให้เจ้าของเปิด thread แล้วพิมพ์เอง (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| หลังเคยส่งข้อความในแท็บหนึ่งแล้ว `document.activeElement` ชี้ `[data-qa="texty_input"]` แต่ `press` (Enter/Backspace/ตัวอักษร) ไม่มีผลเลย ทั้งที่ `visibilityState` = `visible` และ `hasFocus()` = `true` | `inferred` — node ของ composer ที่ค้างใน DOM ยังตอบ `activeElement` แต่ไม่ผูกกับ editor ที่ยังทำงาน; `reload` แล้วค่าที่อ่านได้จากช่องก็ยังไม่ตรงกับที่พิมพ์ | ตรวจว่าคีย์ถึงช่องจริงด้วย `press` ตัวอักษรหนึ่งตัวแล้วอ่านค่ากลับ ถ้าไม่ลงให้เปิดแท็บใหม่ (`tab create --no-active --url`) แล้วทำในแท็บใหม่ ไม่วน retry ในแท็บเดิม (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| ต้องลบข้อความทดสอบที่ส่งผิด แต่ `hover` ที่ข้อความไม่ทำให้ toolbar ของ Slack ขึ้น (`[data-qa="message_actions"]` = 0 ทั้งก่อนและหลัง hover) | Slack เรนเดอร์เมนูของข้อความจาก hover ที่ขับด้วย JS ของตัวเอง — แต่ปุ่ม `More actions` มีอยู่ใน DOM ของ message row แล้วและ trusted click โดน | `click '[data-item-key="<ts>"] [aria-label="More actions"]'` → `click [data-qa="delete_message"]` → `click [data-qa="dialog_go"]` แล้วยืนยันว่า item key นั้นหายจาก DOM (bsk 0.3.1 · Chrome 153 · 2026-09-24 · `verified`) |
| บน Windows Git Bash (MINGW64) `bsk press … /` ตอบ `error: invalid command parameters` / `details: press: unknown key "C:/Program Files/Git/"` (exit 1) แทนที่จะกดปุ่ม `/` — และไม่เห็นอาการนี้ถ้ารันกับ session ปลอม | MSYS ของ Git Bash แปลงอาร์กิวเมนต์ที่เป็น `/` ให้เป็น path ของ Git ก่อนส่งให้ `bsk.exe`; อาการโผล่หลัง bsk resolve session สำเร็จ (`python -c "import sys;print(sys.argv[1:])" /` → `['C:/Program Files/Git/']` ยืนยันกลไกได้โดยไม่ต้องมี session) | ตั้ง `MSYS_NO_PATHCONV=1` เฉพาะคำสั่งนั้น: `MSYS_NO_PATHCONV=1 bsk press … --tab-id N /` → `press ok … key=/` · ใช้ทุกครั้งที่ส่งค่าที่ขึ้นต้นด้วย `/` ผ่าน Git Bash (bsk 0.3.1 · Windows Git Bash MINGW64 · 2026-09-24 · `verified`) |
| หน้าแอปยังแสดงปกติ แต่ `fetch` POST จากในหน้าไป Suitelet ตอบ **HTTP 500 เป็น HTML** `Notice … Your connection has timed out. Please log in again.` (ไม่ใช่ JSON) · GET หน้าเดียวกันได้หน้า `NetSuite Login` · `bsk browsers` แสดง instance ที่สองเชื่อมอยู่ | session NetSuite ของ user นี้หลุดระหว่างงาน (มี browser อีกตัวของ user เดียวกัน · ตรงกับแถว "login ฝั่งหนึ่งแล้วอีกฝั่งหลุด" ด้านบน) — หน้าที่เปิดค้างไม่รู้ตัว | ตีความ 500 ที่เป็น HTML ว่า **ไม่ได้ทำงาน** ไม่ใช่ server error: ยืนยันด้วย GET probe (ได้หน้า Login) และอ่านสถานะ record จาก backend ก่อนลองใหม่ · probe ด้วย action ที่ไม่มีผล (ไม่ใช่ action ที่เขียน) · login ใหม่แล้วผ่านด่าน identity ก่อนทำต่อ (bsk 0.3.1 · Chrome 153 · SB2 2026-09-29 · `verified`: ไม่มีอะไรถูกเขียน) |
| `bsk click`/`fill` ตอบ `IPC read timed out: deadline has elapsed` หรือ `the browser did not become ready for native input` (`Renderer did not become ready for input`) ในจังหวะเดียวกับที่ `evaluate` ยังทำงาน | daemon/renderer ยุ่ง (session ใช้ร่วมหลายงาน) · native input ไม่ได้ถูกส่ง (`no click, key press or wheel input was sent`) | ข้อความบอกเองว่าไม่มี input ถูกส่ง จึง retry ได้ · ถ้าซ้ำ ใช้ `evaluate` เรียก `el.click()` บน handler แบบ delegated แล้ว**ยืนยันผลจากหน้า/backend** (แถว `click ok` ที่ไม่เกิดอะไรด้านบน) · สคริปต์ต้องหยุดเมื่อ `evaluate` คืนค่าว่าง ห้ามเดินขั้นถัดไปต่อ (bsk 0.3.1 · 2026-09-29 · `verified`) |
| login อัตโนมัติ (ข้อยกเว้น DA SB1): หลัง `fill #email`/`#password`/`click #login-submit` ยังกลับมาที่หน้า Login · ช่อง 2FA query ได้ id ว่าง · หลัง 2FA ผ่านด่าน `nlapiGetContext` ไม่ได้ | กรอกก่อนหน้า Login โหลดเสร็จ · id ช่อง 2FA เป็น dynamic (`uif60_input`) และยังไม่ถูกวาด · NetSuite พากลับไปหน้าที่ขอเดิม ซึ่งอาจเป็น Suitelet ที่ไม่มี `nlapiGetContext` | รอ `#email` มองเห็นได้และ `document.readyState==='complete'` ก่อนกรอก · หา input 2FA ที่มองเห็นได้ (`input[type=tel]` ที่มี `offsetParent`) แบบ poll ก่อน `fill` · หลัง login navigate ไปหน้า classic เพื่อผ่านด่าน identity ก่อน แล้วค่อยเปิด Suitelet (§6.4) (2026-09-29 · `verified`) |
| `bsk snapshot` ของหน้า LINE Developers Console หลังกด **Issue** channel access token พิมพ์ **ค่า token เต็ม ๆ** ลง output ของ agent (`@e29 button "" [ctx: <token>]`) — token เข้า transcript/log ทันที | a11y snapshot ใส่ข้อความรอบ ๆ element เป็น `ctx` ของปุ่ม copy ข้างค่าลับ; `grep`/`head` ตัดบรรทัดไม่ได้ช่วยเพราะบรรทัดที่อยากเห็นคือบรรทัดเดียวกับ token | หน้าไหนที่มีค่าลับ (token · channel secret · API key · password ที่แสดงค่า): **ห้าม snapshot ดิบ** — ส่งผ่าน `sed -E 's/[A-Za-z0-9+/=]{24,}/<R>/g'` ก่อนเขียนลงไฟล์/จอ หรือหาปุ่มด้วย `evaluate` ที่คืนแค่ label · ย้ายค่าข้ามแท็บด้วยปุ่ม copy ของหน้า + `press Control+v` ในช่องปลายทาง แล้ว `evaluate` คืนแค่ **ความยาว/ความเท่ากัน** ของสองช่อง ไม่คืนค่า · ถ้าหลุดแล้ว reissue ทันที (LINE ตั้งเวลาให้ token เดิมหมดอายุ 0 ชม. ได้) (bsk 0.3.1 · Chrome 153 · 2026-09-28 · `verified`) |
| `bsk wait-ms --session S 3000` ตอบ `error: unexpected argument '--session' found` · สคริปต์ที่ไม่ตรวจผลจึงอ่านหน้าทันทีหลังคลิก (ก่อน redirect) แล้วหาค่าไม่เจอ | `wait-ms` ของ bsk 0.3.1 ไม่รับ `--session` ต่างจากคำสั่ง tab-scoped อื่น | เรียก `bsk wait-ms 3000` แบบไม่มี `--session` หรือรอด้วยเงื่อนไขบนหน้า (evaluate วนจนเจอ element) · ตรวจ exit/stdout ของทุกคำสั่งในสคริปต์ (bsk 0.3.1 · GitHub settings · 2026-09-26 · `verified`) |
| `bsk emulate --device iphone-14` บน tab ใหม่ แล้วตามด้วย `navigate` ได้ `page operation timed out and extension cleanup could not be confirmed` จากนั้นทุก action ของ tab นั้น (`evaluate` รวมถึงหลัง `tab select`) ตอบ `A page frame is not responding` | ยังไม่ทราบสาเหตุ (CLI/daemon 0.4.0 คู่กับ extension 0.4.2+) | อย่ารอ tab นั้น: ปิดด้วย `bsk_coop.dispatch` + `tab close <id>` (**positional**, ไม่รับ `--tab-id`; runner ที่ต่อ `--tab-id` ให้ทุกคำสั่งจะได้ usage error) · ถ้าต้องตรวจ layout มือถือ ให้อัป CLI/daemon ก่อน หรือใช้เทส jsdom ของหน้า (2026-11-12 · TeibIQ #1925 · `verified`) |
| bsk 0.6.0 (protocol 2.0): `bsk_coop.dispatch(..., ['tab','close',id])` ตอบ `this action needs an explicit current observation`; ส่ง `--context` เดิมได้ `This control context is no longer valid` | reply ของ `cooperate sync --json` ใน 0.6.0 ใช้ key `context_id` (ไม่ใช่ `context`) คู่กับ `observation_id` | ใน `SessionLease` เดียวกัน: `cooperate sync --tab-id T --settle --json` แล้ว `tab close --context <context_id> --observation <observation_id> T` → `closed tab_id=T` · tab ที่หน้าค้างหลัง server restart ต้อง sync ใหม่ทุกครั้ง (teibto-superagent #26 · 2026-12-06 · `verified`) |
| bsk 0.5.0 (protocol 1.9): `flow-runner.py` ล้มที่ step `open` ด้วย `permission_denied` "The strict observation changed before this action" บนหน้า React ที่ยังโหลด · ทุก page action (`navigate`, `click`, `wheel`, `press`, `screenshot`, `tab close`) ตอบ `needs an explicit current observation` | 0.5.0 บังคับ strict observation: ต้องมีทั้ง context และ `observation_id` ระดับบนสุดจาก `cooperate sync --json` ที่ยังไม่ถูกใช้ | ก่อนทุก action: `cooperate sync --tab-id T --settle --json` แล้วส่ง `--context <context> --observation <observation_id>` · `screenshot --full-page` บนหน้าที่ scroll ใน container ตอบ `page loading stalled` → ใส่ `--scope current` (ได้แค่ viewport) แล้วเลื่อนด้วย `wheel --delta-y 800 main` ถ่ายทีละช่วง · `wait-ms` ไม่รับ `--session` · อ่านข้อมูลใช้ `snapshot` (ไม่ต้อง sync) (TeibIQ portfolio 2026-11-21 · `verified`) |
| bsk 0.6 (protocol 2.0) · อ่าน Slack web (app.slack.com) ใน tab ของ agent: `evaluate --unverified` ตัวหนึ่ง timeout (`cancel_cleanup_timeout`, `effect_state: unknown`) แล้วทุกคำสั่งของ tab นั้น (`evaluate`, `navigate`, `sync`) ตอบ `uncertain_prior_effect` / `A page frame is not responding` · ถ้าส่ง `dispatch(..., ['evaluate','--unverified',...])` จะได้ `invalid_params … omit --expect, --observation` | ledger แช่ session (`frozen: true`) จนกว่าจะ reconcile operation ที่ไม่รู้ผล · หน้า Slack หนักและบางครั้งไม่ตอบนานเป็นนาที · browser ที่หลุด (`browser_disconnected`) ทำให้ session หายทั้งหมด | `evaluate --unverified` ส่งแค่ `context_args(run)[:2]` (ไม่ผ่าน `dispatch`) · ถ้า op ที่ค้างเป็นสคริปต์อ่านอย่างเดียว ตรวจแล้ว `bsk ledger resolve --session S --tab-id T --operation-id <op>` · ใส่ `timeout` รอบทุกคำสั่งและเขียนผลลงไฟล์ทีละ thread เพื่อไม่ให้ loop ค้างทั้งชุด · session หาย ให้ `bsk-shared.py ensure` ใหม่แล้วเปิด tab ใหม่ · tab ที่สร้างด้วย `--no-active` มี `document.visibilityState = hidden` ทำให้ Slack (และ SPA ที่ lazy-load) ไม่โหลด thread pane (ค้าง "Loading thread…", ได้ 0 ข้อความ) → `bsk tab select <tab>` ก่อนอ่าน แล้วได้ข้อความครบ (2026-12-23 · `verified`) |
| เปลี่ยนไฟล์ unpacked extension ทับ path เดิมแล้ว daemon ยังพิมพ์ `kicked: protocol major mismatch (peer=1.9, local=2.1)` ทุกวินาที และ `browsers connected 0` ทั้งที่ `manifest.json` เป็นรุ่นใหม่และ restart Chromium แล้ว | extension id ของ `--load-extension` มาจาก path (เมื่อ manifest ไม่มี `key`) · profile จึงใช้ service worker รุ่นเก่าที่ลงทะเบียนไว้กับ id เดิม (ดู `extensions.settings.<id>.service_worker_registration_info.version` ใน `Default/Preferences`) | วางแต่ละรุ่นใน path ที่มีเลขรุ่น (`…/bsk-ext-0.7.1`) แล้วชี้ `--load-extension` และ `--disable-extensions-except` ไปที่นั่น · ต่อได้ใน 2–3 s โดยไม่ต้องล้าง profile (cookie/login อยู่ครบ) (bsk 0.7.1 · Chromium build 1248 · Linux arm64 · 2026-12-23 · `verified`) |
| `bsk-daemon.service` (`Restart=always`) เริ่มใหม่ทุก 10 นาทีเป็นพันครั้ง; log มี `exceeded idle threshold; exiting` · หรือวนทุก 10 s ด้วย `another daemon is already serving: daemon lock … is already held` | daemon ปิดตัวหลัง idle 600 s เมื่อไม่มี browser ต่อ แม้รัน `--foreground` · กรณีหลังคือ auto-update เคย handover ไปเป็น daemon แบบ detached นอก supervisor | ตั้งแต่ 0.7.1 ใช้ `bsk daemon start --foreground --daemon-idle never` ใน unit · กรณี lock: ตรวจว่า `active sessions 0` แล้ว `bsk daemon stop` ตัวที่ detached ให้ supervisor เปิดแทน (Linux · 2026-12-23 · `verified`) |
| `bsk click @eN` บน `[role=option]` ใน dialog React (GitHub "Select repositories") ตอบ `browser rejected the underlying CDP call` แต่ `@eN` ปุ่มอื่นในหน้าเดียวกันคลิกได้ | ยังไม่ทราบสาเหตุ | `evaluate` หา option ด้วยข้อความตรงตัวแล้ว `el.click()` และยืนยันจาก `aria-selected`/snapshot ถัดไป (bsk 0.3.1 · Chrome 153 · 2026-09-26 · `verified`) |
| ต้องย้าย secret ที่หน้าเว็บแสดงครั้งเดียว (เช่น GitHub PAT) ไปเซิร์ฟเวอร์ | output ของ bsk ที่ redirect ลงไฟล์ / snapshot จะเก็บค่าไว้ในเครื่อง | อ่านค่าด้วย `evaluate` ภายในสคริปต์ Python (ถือ `SessionLease`) แล้วส่งเข้า `ssh … python3` ทาง **stdin** ห้ามเขียนลงไฟล์หรือพิมพ์ · ห้าม snapshot หน้านั้น · token ของ GitHub อยู่ใน `input.value` ไม่ใช่ `innerText` (2026-09-26 · `verified`) |
| `bsk emulate --width 390 --height 844 --mobile --accept-language th` ตอบ `--accept-language requires --ua` (exit 1) แต่สคริปต์ไม่ตรวจ rc ทุก state ที่ตั้งใจวัด 390 px จึงถูกวัดที่ขนาดหน้าต่างจริง (1440×900) และดูเหมือนผ่าน | `--accept-language` ต้องมาคู่กับ `--ua` · viewport ที่ไม่ได้ตั้งให้ตัวเลขที่ดูน่าเชื่อ เห็นได้จากค่าที่เท่ากันทุกความกว้างเท่านั้น | ไม่ส่ง `--accept-language` (ตั้งภาษาผ่าน cookie/setting ของแอปแทน) หรือส่ง `--ua "<navigator.userAgent ของ tab>"` ด้วย · ตรวจ exit code ของ `emulate` ทุกครั้ง · ทุก state บันทึก `innerWidth + 'x' + innerHeight` แล้วให้ state นั้น FAIL เมื่อไม่ตรงกับเป้า (2026-10-04 · TEIBOS ERP lane · `verified`) |
| `emulate --width 1440` ครั้งแรกใน tab ที่เพิ่ง `tab create` ไม่มีผล: `innerWidth` อ่านได้เท่าความกว้างหน้าต่างจริง สามรอบติด ส่วน viewport ถัดไปใน tab เดียวกันตั้งได้ | ยังไม่ทราบสาเหตุ (`inferred`: เกี่ยวกับ tab ใหม่ที่ยังไม่เคย emulate) | บันทึก `innerWidth` ในทุก probe แล้วทิ้งแถวที่ความกว้างไม่ตรงกับที่สั่ง หรือ emulate ทิ้งหนึ่งครั้งก่อน viewport แรกที่วัดจริง (2026-11-26 · TEIBOS ERP lane · `verified`) |
| `bsk screenshot --full-page` (หน้า list ยาวที่ 768 px) ไม่คืนเลย แล้วทุกคำสั่งถัดไปของ session ตอบ `session already has an unfinished command` · kill client (python/`bsk.exe`) ไม่ช่วย · `bsk session stop` ที่ส่งระหว่างนั้นถูกปฏิเสธ แต่ไปมีผลราว 15 นาทีให้หลัง และหยุด session ใต้ run ถัดไป (`session not registered`) | daemon ถือคำสั่งที่ค้างไว้จนหมด timeout ของตัวเอง ไม่ขึ้นกับ process ฝั่ง client · คำสั่ง stop ถูกเก็บไว้ทำทีหลัง | ใส่ `--scope current --timeout 40s` ทุกครั้งที่ถ่าย full-page และ fallback เป็นภาพ viewport · session ที่ busy ให้รอ (probe ด้วย `evaluate` `1+1` เป็นระยะ) **ห้าม** `session stop` (2026-09-28 · TEIBOS ERP lane · `verified`) |
| ระหว่าง bsk อัปเดตตัวเอง (0.3.1 → 0.3.2) ทุกคำสั่งพิมพ์ banner แจ้งอัปเดตลง **stdout** · wrapper ที่อ่านบรรทัดสุดท้ายเป็นผล (URL, session id) ได้ banner แทน จึงรายงาน `NO_SESSION` ทั้งที่ login อาจผ่านจริง · ช่วงเดียวกัน session ตอบ `unfinished command` ~1–2 นาที และ shared session หยุดไปกลางงาน | banner ของ CLI ออก stdout ไม่ใช่ stderr · daemon อัปเกรดตัวเองแล้ว session เดิมหาย | wrapper ทุกตัวเรียก `bsk --quiet …` และอ่านผลจาก `--json` ไม่ใช่บรรทัดสุดท้าย · หลัง daemon อัปเกรดให้ `bsk-shared.py ensure` ใหม่ก่อนชุดงานถัดไป (bsk 0.3.1 → 0.3.2 · 2026-09-30 · TEIBOS ERP lane · `verified`) |
| driver ใช้ทั้ง object ที่ `--json` คืนเป็น URL แล้ว `navigate` ไปที่ `{'ok': True…}` (`Cannot navigate to invalid URL`) | `bsk evaluate … --json` คืน `{"ok":true,"tab_id":…,"value":<ผล>}` — ผลอยู่ใน **`value`** ไม่ใช่ `result` · `tab create --json` คืน `{"tab_id","window_id","url"}` | อ่าน `value` / `tab_id` ตามชื่อ key · ค่าใน `value` ของ `evaluate` อาจเป็น JSON string ที่ต้อง parse อีกชั้น (2026-10-20 · TEIBOS ERP lane · `verified`) |
| Chrome ของ profile QA ที่เปิดจาก Git Bash ด้วย `( "<chrome.exe>" … & )` ตายพร้อม shell ของ tool call ถัดไป แล้ว bsk ตอบ `BSK_NOT_READY` (ไม่พบ browser) และ session หาย | process ที่เปิดจาก subshell ของ Git Bash ไม่ได้ detach จริงบน Windows | เปิดด้วย PowerShell: `powershell -NoProfile -Command "Start-Process '<chrome.exe>' -ArgumentList '--user-data-dir=<profile dir>','--no-first-run','about:blank'"` แล้วรอจน `bsk browsers` เห็น instance ก่อน `bsk-shared.py ensure` (2026-10-13 · TEIBOS ERP lane · `verified`) |
| `bsk upload` ตอบ `{"code":-32000,"message":"Not allowed"}` (หรือ `-32602`) ทั้ง `--mode input` และ `drop` บน profile QA | extension ตั้งไฟล์ให้ file input ใน profile นั้นไม่ได้ | ตั้งไฟล์ผ่าน CDP ของ Chrome ตัวนั้นเอง (`DOM.getDocument` → `DOM.querySelector` → `DOM.setFileInputFiles`) แล้วขับต่อด้วย bsk หรือใน `evaluate` สร้าง `File` ใส่ `DataTransfer` ตั้ง `input.files` แล้ว dispatch `change` · ทั้งสองทางหน้าเว็บเห็น change event ปกติ และ upload path จริงยังทำงาน (2026-10-12, 2026-11-21 · TEIBOS ERP lane · `verified`) |
| `bsk-shared.py ensure` พิมพ์ `BSK_BROWSER_AMBIGUOUS` เมื่อมี Chrome เชื่อมอยู่สองตัว แต่ driver ที่เอาบรรทัดสุดท้ายของ stdout เป็น session id **ค้างเงียบ** หลายนาที | ensure ไม่เดาว่าจะใช้ browser ไหน (ตั้งใจ) · driver ไม่ตรวจ exit code | `bsk browsers` เลือก instance ที่ถือ shared session อยู่แล้ว แล้วส่ง `--browser <id>` · driver ต้องตรวจ exit code ของ `ensure` ก่อนใช้ stdout (2026-11-16 · TEIBOS ERP lane · `verified`) |
| ทุกคำสั่งถัดไปล้มด้วย `invalid value 'None' for '--tab-id'` ซึ่งบังข้อผิดพลาดจริง · หรือแย่กว่านั้นเมื่อ tab id เป็นค่าว่าง คำสั่งที่ไม่ pin ไปโดน **active tab ของ session** (ซึ่งอาจเป็นของ lane อื่น) | `tab create` ล้มแต่ driver เก็บ `TAB=None`/ค่าว่างแล้วไปต่อ | assert ว่าได้ tab id ก่อน page action แรกเสมอ และให้ `tab create` ที่ล้มหยุด driver พร้อมข้อความเดิมของ bsk · runner ทำแล้ว (`BSK_TAB_UNPINNED`) · รูปคำสั่งคือ `bsk tab create --session S --no-active --url about:blank --json` (`--session` อยู่หลัง sub-subcommand) (bsk 0.5.0 · 2026-11-13, 2026-11-19 · TEIBOS ERP lane · `verified`) |

## 5. Performance ที่วัดได้ (NetSuite SB2, สร้าง customer + Sales Order หนึ่งคู่)

| รุ่นของสคริปต์ | engine | ต่อคู่ | คำสั่งต่อคู่ |
|---|---|---|---|
| baseline: หนึ่ง evaluate ต่อ field, วน re-fire customer, poll save ทุก 1 วิ | `cdp.py` แบบ process ต่อคำสั่ง | 64.6 s (n=1) | 53 |
| baseline เดียวกัน | `bsk` | 68.1 s (n=1) | 53 |
| tuned: รอ `NS.form.isInited()`, ตั้ง field ทั้งชุดใน evaluate เดียว, poll save ทุก 0.25 วิ | `bsk` | **median 47.7 s** (min 43.7 · max 51.0 · n=6, 6/6 ผ่าน, 0 retry, 0 dialog) | 20–28 |

- ค่าใช้จ่ายของ transport: `bsk` ≈ 33–58 ms ต่อคำสั่ง; `cdp.py` แบบเปิด process ใหม่ทุกคำสั่ง ≈ 205 ms
  (JSONL session ของ runner ไม่ได้อยู่ในการเทียบนี้). หลัง tune transport เหลือ ~2–3% ของเวลาทั้งหมด
- ที่เหลือเป็นเวลาของ NetSuite เอง และ engine ไหนก็ลดไม่ได้: บันทึก Sales Order ~11.9 s · sourcing หลังเลือก customer ~9.6 s ·
  เปิดฟอร์ม Sales Order จนพร้อม ~7.4 s
- Agent Window แบบ `--no-focus` (พื้นหลัง) เทียบกับแบบ focus: 48.1 s กับ 47.2 s (n=3 ต่อฝั่ง) — **ไม่ต่างกัน**;
  ใช้ `--no-focus` เพื่อไม่กวนคนที่ใช้ browser อยู่
- การ tune ที่ได้ผลจริงคือ **ลดจำนวนรอบที่รอผิดจังหวะ** ไม่ใช่เปลี่ยน engine: baseline เสีย ~24 s ไปกับการ re-fire customer
  ก่อนฟอร์มพร้อม

## 6. มาตรฐานการขับ NetSuite ผ่าน `bsk`

สกัดจากการทดสอบ UI จริงบน SB2 สี่รูปแบบพร้อมกัน (2026-09-19): O2C หลัง Sales Order · input จริงเทียบ nlapi ·
flow read-only ผ่าน runner 3 รอบ · edit + validation + dirty form. ทุกข้ออ้างสิ่งที่เห็นจริง; ตัวเลขมีแถวใน
`docs/CLAIMS-AUDIT.md`. harness ตัวอย่างที่ฝังข้อ 6.1–6.4 ไว้แล้ว: `examples/nsbsk.py`.

### 6.1 ความพร้อมของหน้า

| กฎ | หลักฐาน |
|---|---|
| หน้า **ฟอร์ม**: รอ `NS.form.isInited()` ก่อนแตะ field แล้วตั้งค่าครั้งเดียว | ฟอร์ม Sales Order พร้อมหลัง `load` อีก 7–10 s; ตั้งก่อนนั้น sourcing หายเงียบ (baseline เสีย ~24 s) |
| ก่อน **คลิก** ใด ๆ บนหน้า record (tab, ลิงก์ในฟอร์ม): รอ `NS.form.isInited() && NS.form.isValid()` | anchor ของ tab มี `onclick="if (NS.form.isInited() && NS.form.isValid()) ShowTab(...)"` — ถ้า tab ก่อนหน้ายัง lazy-load อยู่ คลิกถูกทิ้งเงียบและ `bsk` รายงานว่าคลิกสำเร็จ: Relationships 1/3 → 3/3 |
| หน้า **view**: `navigate --wait-until domcontentloaded` แล้วรอ element ที่ต้องใช้ (`#edit`) | 4,888 → 4,124 ms (−16%) |
| หลังคลิกที่เปลี่ยนหน้า รอ **ปลายทาง** (`location.href` + heading) ห้ามใช้ `wait` แบบกำหนดเวลา | 17.2 s → 3.7 s (−78%), 3/3 ทั้งสองแบบ |

### 6.2 การคลิกและการกรอก

| กฎ | หลักฐาน |
|---|---|
| งานเตรียมข้อมูลใช้ nlapi (`fire=true, sync=true`); input จริงใช้เมื่อ **พฤติกรรมของ widget** คือสิ่งที่ทดสอบ | field phase เท่ากัน (2.2 s ทั้งคู่) แต่ input จริงใช้คำสั่ง 54 ต่อ 24 และมีกับดักค่าผิดเงียบ |
| ห้าม `bsk fill` ลงช่อง dropdown (`inpt_<field>_N`) และห้าม `bsk select` | `fill` ได้ `{"inpt":"Service","hddn":"","api":""}` — จอถูก ค่าว่าง; ฟอร์ม classic มี `<select>` 0 ตัว |
| dropdown ด้วย UI จริง = trusted click ที่ `input[id^=inpt_<field>_]` → รอ `div.dropdownDiv` → trusted click แถว `#nlN` | วิธีเดียวที่ commit ค่า; ถ้า list ไม่เปิดใน 1 s ให้คลิกซ้ำ (คลิกระหว่าง sourcing หลัง subsidiary ถูกกลืน) |
| หลังทุก field: `nlapiGetFieldValue(field)` ต้อง **เท่ากับ internal id ที่ตั้งใจ** — ไม่ใช่แค่ไม่ว่าง | `press "C"` บน dropdown เลื่อนไปตัวถัดไปและ commit: status 13 → 15 เงียบ ๆ |
| ตรวจ `offsetParent` ของ field และเปิด subtab เจ้าของก่อน | `currency`/`terms` อยู่ใน `financial_div` ที่ซ่อนจนกว่าจะคลิก `#financialtxt` |
| ห้ามกด Enter ใน field; ห้ามใช้ภาพหน้าจอหรือค่าที่เห็นเป็นหลักฐานของค่าที่เก็บ | Enter = submit; `inpt` กับ `hddn` แยกกันได้ (`{"inpt":"CUSTOMER","hddn":"13"}`) |
| หาปุ่ม action ด้วย **classic id** (`#edit`, `#approve`, …) + label เท่ากันพอดี + `offsetParent` ไม่ null | จับ substring "actions" ไปโดน "MFG Transactions" → `element_not_visible` |
| ไม่มีปุ่ม = ถูกบล็อก; ห้ามเลี่ยงด้วย URL `transform=` | SO ที่ยังไม่อนุมัติยังเปิดฟอร์ม Item Fulfillment พร้อม `#submitter` ได้ (HTTP 200) |

### 6.3 Save และการแจ้งปัญหา

| กฎ | หลักฐาน |
|---|---|
| ยืนยัน save ด้วย **marker ในหน้า** ที่ต้องหายไป (`window.__navmark`) ไม่ใช่ `id=` ใน URL | URL ของโหมด edit มี `id=` อยู่แล้ว — probe แบบเดิมรายงานสำเร็จโดยยังไม่ได้ save |
| หลังคลิก Save อ่าน `window.__alerts` คู่กับ marker: marker ยังอยู่ + มี alert = ถูกปฏิเสธในหน้าเดิม | mandatory ว่าง, VAT ยาวเกิน, และ "Another user has updated this record…" มาเป็น `alert` ทั้งหมด; `.uir-alert-box` ไม่ถูกใช้เลยบนฟอร์ม customer |
| ห้ามเรียก `save_record()` เพื่อวินิจฉัย | เป็นการ submit จริงอีกครั้ง |
| `bsk fill` ที่ตอบ `fill_value_mismatch` คือ **ผลของ validation** ห้าม retry | field VAT ตัดเหลือ 13 ตัว + alert ระหว่างพิมพ์ |
| `effect_state: unknown` (`input_cleanup_failed`) = input ถูกส่งแล้ว: สังเกตหน้า ห้ามสั่งซ้ำ | คลิก View ล้มแบบนี้ 1 ใน 4 ทั้งที่ navigation เกิดจริง · runner: `BSK_EFFECT_UNKNOWN` |
| ปิดท้ายทุกขั้นด้วย `fetch('<record>.nl?id=N&xml=T')` | ไม่ได้รับผลจากฟอร์ม stale ที่เปิดค้าง; NetSuite มี optimistic lock (`version` + `lastmodifieddate`) — save ที่ชนถูกปฏิเสธ ไม่ใช่ last-write-wins บน customer |

### 6.4 Dialog, dirty form และหน้าที่ไม่ใช่ classic

| กฎ | หลักฐาน |
|---|---|
| ติดตั้ง guard ระดับหน้าเว็บทุกครั้งที่เปลี่ยนหน้า และ assert `dialogs` ว่างหลังทุก `navigate` | 0 dialog ตลอดทุก loop; เคสควบคุมที่ใส่ handler เองพิสูจน์ว่า `beforeunload` ที่หลุดจะโผล่ใน `dialogs` เป็น `accepted` |
| ไม่ต้องติดตั้ง guard ซ้ำหลังพิมพ์จริง | `onbeforeunload` ยังเป็น `null` หลัง keystroke จริง 2/2; ตรวจด้วย `=== null` เพราะ `typeof null` คือ `"object"` |
| ทิ้งฟอร์ม dirty ด้วย `navigate` ได้เลย | ไม่มี prompt และค่าถูกทิ้ง 3/3 (ยืนยันฝั่ง server) · อย่าใช้ `NS.form.isChanged()` — เป็น `true` ตั้งแต่โหลด |
| หน้าไม่มี `nlapiGetContext` (suitelet/React/Notice): ผ่านด่านได้เมื่ออยู่บน host ของ sandbox **และ** session เดียวกันเคยพิสูจน์ company + SANDBOX บนหน้า classic แล้ว | Batch Approval ของ bundle APC (`scriptlet.nl?script=2024`) เป็น React; host อย่างเดียวไม่พอสำหรับด่านแรก |
| ห้าม `DOMParser` กับหน้าฟอร์มทั้งหน้า; ใช้ regex บน text หรือ `xml=T` | parse หน้า 2.7 MB ทำ session ตาย; scan `querySelectorAll('*')` 16.7 s เทียบ query เจาะจง 24 ms |

### 6.5 Flow read-only ผ่าน `--engine bsk`

- หนึ่ง pattern ต่อหนึ่ง flow และ scenario ยืนยันตัวตนขึ้นก่อน — scenario ที่ล้มหยุดทั้ง run
- พิสูจน์การสลับ tab ด้วยการมองเห็น (`#<tab>_div.offsetParent!==null` และ tab ก่อนหน้า `===null`) — `innerText` ของ div ที่ซ่อนยังคืนข้อความ = false pass
- filter/sort ของ list ใช้ URL parameter แล้ว assert คุณสมบัติของข้อมูล (id เรียงลง, status เดียว) ไม่ใช่แค่ heading
- negative case (record ไม่มี / Page not found) แยก flow: หน้า Notice ของ NetSuite throw `TypeError … appendChild` เอง console gate จึงทำให้ verdict เป็น FAIL ทั้งที่ assert ผ่าน 3/3
- 27/27 identity step ผ่าน, 0 dialog, 3 รอบ

### 6.6 `perf_budget_ms` ที่แนะนำ (ค่าสูงสุดที่เห็น × ~2)

| ชนิดหน้า | median ที่วัดได้ | budget |
|---|---|---|
| home / context | 2.2 s | 10000 |
| list มาตรฐาน (≤500 แถว) | 2.3 s | 10000 |
| transaction list 1000 แถว | 7.7 s | 20000 |
| saved-search list → results | 4.1 s + 1.6 s | 15000 |
| record view ผ่าน `open` (SO 5.5 s · item 3.5 s) | — | 20000 (item 15000) |
| record view ผ่านคลิก + รอปลายทาง | 2.2–3.7 s | 15000 |
| สลับ tab | 0.4 s | 5000 |
| หน้า error / Notice | 2.0 s | 10000 |
| ฟอร์ม edit จนพร้อม | ~18 s (SO) · ~3 s (customer) | วัดต่อฟอร์ม |
| edit → save → verify (customer) | 8.2 s (7.6–10.8) | — |
| สร้าง customer + Sales Order | 47.7 s (43.7–51.0) | — |

### 6.7 หน้า React/suitelet และ workflow ที่ต่อหลาย record

จากรอบที่เดิน Order-to-Cash เต็ม loop (2026-09-19): สร้าง Sales Order ด้วย item ที่มีสต็อกจริงได้ (40.3 s, 0 dialog)
แต่ **หยุดที่ approve** — bundle อนุมัติของ account ไม่ได้สร้าง control record ให้ SO ใบนั้น หน้า Batch Approval จึงไม่มีแถวให้กด.
fulfill และ invoice **ยังไม่ได้ขับ**.

| กฎ | หลักฐาน |
|---|---|
| ก่อนขับ stage ของ workflow แบบ custom ให้พิสูจน์ **control record ของ workflow นั้น** ไม่ใช่สถานะ native | SO เป็น `Pending Approval` แต่ search `customrecord_apc_record_approval_level` ตาม transaction ได้ 0 แถว; SO ที่อยู่ในคิวจริงมี record (`level 1`, approver "Sales Manager") |
| อย่าเชื่อสิ่งที่คิวแสดง — ตรวจ transaction ของแต่ละแถวฝั่ง server | สองแถวที่ขึ้น "รออนุมัติ" ฝั่ง server เป็น `fullyBilled` และ `pendingFulfillment` ไปแล้ว |
| บนหน้า React รอ **text marker จากข้อมูล** (`body.innerText` มี prefix ของเลขเอกสาร) ไม่ใช่ `<table>/<tr>/checkbox` | หน้า Batch Approval มี `<table>` 0, `<tr>` 0, checkbox 0 — wait บน `tr` หมดเวลา 45 s ขณะที่ marker คืนทันทีที่ข้อมูลมา (~9–11 s) |
| ระบุแถวด้วยการหา element ในสุดที่มีเลขเอกสาร แล้วไต่ขึ้นไปหา ancestor ที่ถือปุ่ม action | grid เป็น div ล้วน; selector แบบ `tr,li,[role=row]` ไม่เจออะไร |
| ปุ่ม action ที่ `offsetParent === null` แปลว่า "แถวยังไม่ active" ไม่ใช่ "ไม่มีสิทธิ์" | ปุ่ม อนุมัติ/ปฏิเสธ อยู่ใน DOM ของทุกแถวตั้งแต่ก่อนเลือก |
| ห้ามใช้ substring ใน HTML ของ list หลาย MB เป็นหลักฐานว่า record ผูกกัน — query field | list 2.28 MB `indexOf(เลขเอกสาร)` ได้ `true` ทั้งที่ไม่มี record ไหนอ้างถึง |
| ช่องค้นหาแบบ controlled input ของ React ไม่ตอบ `bsk fill` — กรองด้วย tab/URL แทน | พิมพ์เลขเอกสารแล้ว list ไม่เปลี่ยน |
| `evaluate` ที่ `fetch('/app/...')` บน session ใหม่ล้ม `Failed to parse URL` เพราะ tab ยังเป็น `about:blank` — เปิดหน้า classic ก่อนเสมอ | ได้ทั้ง base URL และด่าน identity ของหน้า non-classic ในคราวเดียว |
| availability ต่อ location ต้องมาจาก search (`locationquantityavailable`) — `item.nl?xml=T` ไม่มี machine `locations` | item 617: non-lot, non-serial, ไม่มี bin, available 1000 ที่ location 30 |
| stage ที่ไม่มีทางเดินที่ชอบธรรม: เก็บ (ก) ปุ่มที่มองเห็นบน record (ข) ข้อความของคิว (ค) approver ใน control record แล้ว **หยุด** | ห้ามใช้ URL `transform=` หรือแก้ field สถานะเพื่อสร้างการเปลี่ยนสถานะเอง |

### 6.8 Order-to-Cash ครบ loop (SB2, 2026-09-20)

`SO-TH-260900019` เดินจาก UI จริงจนจบ: สร้าง SO → Send to Approve → Approve → Item Fulfillment `IFS-TH-260900002`
(Shipped) → Invoice `INT-TH-260900001` (107.00, ภาษี 7.00) → SO เป็น **Billed**. ทุกขั้นยืนยันกับ record XML ฝั่ง server,
0 dialog, ใช้ Agent Window เดียว. ก่อนจะผ่านได้ต้องแก้บั๊กของ bundle อนุมัติ 5 จุด (`Teibto/TEIBTO-Approval-Control#15`) และตั้ง
parameter ที่ขาดของกลไกอนุมัติตัวที่สองหนึ่งตัว.

| ขั้น | ขับด้วย | เวลา |
|---|---|---|
| สร้าง SO (item มีสต็อก) | nlapi + `ns_save()` | ~37–40 s |
| Send to Approve | trusted click `#custpage_btn_sendtoapprove` | ผลฝั่ง server ตามมา ~15 s |
| Approve | trusted click `#custpage_btn_approve` บนหน้า SO | หน้า re-render เอง |
| Fulfill | `#process` → ฟอร์ม Item Fulfillment → `shipstatus=C` → save | 56.6 s (ฟอร์มพร้อม 15.2 s · save 24.5 s) |
| Invoice | `#nextbill` → ฟอร์ม Invoice → save | 109.4 s (ฟอร์มพร้อม 37.6 s · save 55.2 s) |

| กฎ | หลักฐาน |
|---|---|
| ปุ่มของ bundle (`form.addButton`) เป็น **fire-and-forget**: `onclick` แค่โหลด AMD module; ไม่มี confirm/modal/navigation. ถือว่า commit ทันทีที่คลิก แล้ว poll server ≥30 s — ห้ามคลิกซ้ำ | Send to Approve: ผลมาถึงที่ ~15 s; `typeof window.<fn>` เป็น `undefined` เสมอ จึงใช้เป็นสัญญาณพร้อมไม่ได้ |
| หน้า **view** พร้อมเมื่อ `#edit` อยู่ + `NS.form.isValid()` — `NS.form.isInited()` ไม่เคยเป็น true บนหน้า view | รอ `isInited()` บนหน้า view = ค้าง 45 s |
| `input_cleanup_failed` (`EffectUnknown`) เกิดซ้ำได้ **ต่อปุ่ม** ไม่ใช่สุ่ม: จับ exception แล้วรอปลายทาง ห้ามคลิกซ้ำ | `#process` 3/3 และ `#nextbill` 1/1 — navigation เกิดจริงทุกครั้ง |
| save ที่ SuiteScript ปฏิเสธลงที่หน้า **`Notice`** (ไม่ใช่ `Error`, ไม่มี alert): อ่าน `document.body.innerText` ของหน้านั้น และกลับไปหน้า classic ก่อนเรียก `nlapi*` | `SOA_FULFILL_BLOCKED …`; harness คืน `rejected` ทันทีแทนการรอจนหมดเวลา |
| record เดียวอาจมี **กลไกอนุมัติมากกว่าหนึ่งตัว** — ก่อนสรุปว่า "อนุมัติแล้ว" อ่านทุก field ที่ชื่อมี `approval` จาก `xml=T` | APC = 3 (Approved) ขณะที่ `custbody_soa_approval_status = Pending Approval` และ script อีกตัวปฏิเสธ fulfillment |
| สคริปต์ที่เปลี่ยนข้อมูลต้องตรวจ precondition ของตัวเองก่อนคลิก (ปุ่มอยู่ + label ตรง + สถานะฝั่ง server) | รันซ้ำหลังสคริปต์ตายกลางทาง: ด่านปฏิเสธ (`Approve button not clickable`) แทนการอนุมัติซ้ำ; ขั้น invoice ปฏิเสธเมื่อเจอสองปุ่ม (`nextbill`, `billremaining`) จนกว่าจะระบุปุ่ม |
| field สถานะที่เป็น `input[type=hidden]` และถูกเขียนโดย `beforeSubmit` เท่านั้น **ไม่ใช่ affordance** — เก็บหลักฐานแล้วหยุด; ทางแก้คือ config ที่ script เองบอกว่าขาด | `custscript_soa_thb_currency_id` ไม่ถูกตั้ง → SO ทุกใบถูกพัก; ตั้งเป็น id ของ THB แล้ว SO ใหม่ได้ `Approved` ตอนสร้าง |

### 6.9 ด่าน login: session เดิม → `.env` → คน

```powershell
$env:BSK_AUTO_START = '0'
$sid = python scripts/bsk-shared.py ensure
python scripts/bsk-login.py ensure --session $sid --company 4089685_SB2   # รันจาก root ของโปรเจกต์ที่มี .env
```

ลำดับการทำงาน และแต่ละขั้นทำเฉพาะเมื่อขั้นก่อนหน้าไปต่อไม่ได้:

1. เปิด `https://<account>.app.netsuite.com/app/center/card.nl` ใน tab ของตัวเอง. ถ้ามี `nlapiGetContext` อยู่แล้ว จะได้ `via=existing`
2. หา credential ตามลำดับ `--env-file` → `TEIBTO_LOGIN_ENV` → `./.env` (ไม่ไล่ขึ้นไปหาใน parent dir). ใช้ได้เมื่อ
   `NS_ACCOUNT_ID` เท่ากับ `--company` และเป็น sandbox (`_SB<n>`); ถ้าเป็น production ต้องตั้ง
   `NS_AUTO_LOGIN_PRODUCTION=1` ในไฟล์เดียวกันด้วย. จากนั้นเข้าทาง native `system.netsuite.com/pages/customerlogin.jsp?c=<id>`
   (ข้าม SSO) → ตั้งค่า `#email`/`#password` ด้วย JS (native setter + `input`/`change`) → trusted click `#login-submit` แล้วได้ `via=env`
3. หน้า 2FA: รอฟอร์มขึ้นหลัง "Logging in..." (≤15 s) → ติ๊ก *Trust this device* ด้วย trusted click แล้วกรอก TOTP (RFC 6238, stdlib) เมื่อรหัสเหลือเวลาอย่างน้อย 12 s
4. ถ้าทางอื่นไม่สำเร็จ: ยก tab ขึ้นหน้า แล้วพิมพ์ `ACTION REQUIRED: …` ลง stderr แล้ว poll ทุก 5 s (อ่านอย่างเดียว ไม่ navigate
   ระหว่างที่คนอยู่บนหน้า login/2FA) จนถึง `--wait-seconds` (ค่าเริ่มต้น 900) เมื่อคน login เสร็จจะได้ `via=user`
5. ทุกเส้นทางจบที่ด่านเดียวกัน คือ company และ environment ต้องตรง. ถ้าไม่ตรงจะ exit 4 และไม่สลับ account/role ให้เอง

| exit | ความหมาย | agent ทำต่ออย่างไร |
|---|---|---|
| 0 | พร้อม (`via` บอกว่าเข้าทางไหน) | ทำงานต่อ · cookie ใช้ร่วมทั้ง profile ทุก tab จึง login แล้ว |
| 2 | config ผิด เช่นไม่มี `--session` | แก้คำสั่ง |
| 3 | ไม่มีใคร login ทันเวลา | ส่ง notification ถึงเจ้าของ แล้วไปหยิบงานอื่นที่ไม่ต้องใช้ browser |
| 4 | login อยู่ แต่เป็น account/environment อื่น | หยุด และรายงาน |
| 5 | `bsk` ล้ม | ตรวจ daemon (`bsk-daemon-ops`) ห้ามสลับไป CDP |

| กฎ | เหตุผล |
|---|---|
| login ล้ม 1 ครั้ง = เลิกใช้ credential ทันที แล้วรอคน | ถ้าลองรหัสผิดซ้ำ account จะถูกล็อก · คลิกซ้ำได้เฉพาะเมื่อหน้ายังไม่ได้ส่ง request เลย (marker ในหน้ายังอยู่) |
| การถูกปฏิเสธถูกจำข้ามการรัน: gate เก็บ sha256 ของ account+email+password (ไม่เก็บค่าจริง) ไว้ที่ `~/.teibto/ns-login/rejected.json` (`TEIBTO_LOGIN_REJECTED` ใช้เปลี่ยน path ได้) รันครั้งต่อไปที่ใช้ค่าเดิมจะไม่กรอก และรอคนพร้อมบอกว่าต้องอัปเดตไฟล์ไหน · เมื่อค่าใน `.env` เปลี่ยน จะลองได้หนึ่งครั้ง และ login สำเร็จแล้วลบรายการนั้นออก | 2026-11-13 credential ของ 4089685 ที่ใช้ได้ล่าสุดเมื่อ 2026-10-05 ถูกเปลี่ยนรหัสใน NetSuite โดยไม่มีใครอัปเดต `.env` จึงถูกกรอกผิดซ้ำ 2 ครั้งในวันเดียว จากเครื่องมือคนละตัว (#177) · **ห้ามกรอก login เองนอก gate** (สคริปต์ playwright ของโปรเจกต์ หรือ `bsk fill` ด้วยมือ) เพราะทางเหล่านั้นไม่เห็นรายการนี้ |
| ช่อง email/password ตั้งค่าด้วย JS ไม่ใช้ trusted `bsk fill` (เจ้าของอนุมัติ 2026-11-14, #179) | input จริงเป็น user gesture ทำให้ Chrome autofill รหัส netsuite.com ที่ profile บันทึกไว้ลงสองช่องห่างกัน 2 ms. bsk 0.5.0 ถือว่าเป็นคนพิมพ์: ยกเลิก fill (`User activity revoked this action`, `effect_state: unknown`), ถือ tab ใน `mode: human, editing: true` เกิน 3 นาที และ fill ซ้ำบนช่องเดิมถูกบล็อกด้วย `mutating action blocked: prior tool.fill` จนกว่าจะ `bsk sync` หลัง hand-back · intent ledger ของ bsk เก็บแค่ `script(len=N)` ไม่เก็บเนื้อ script · ใช้ได้เฉพาะในด่านนี้ ห้ามกรอก login ด้วย JS นอก gate |
| กรอก credential เฉพาะบน `https` + `*.netsuite.com` และตรวจซ้ำก่อนกรอกทุกครั้ง | redirect ไป IdP หรือ host อื่นต้องไม่ได้รับรหัสผ่าน |
| ค่า credential ไม่ถูกพิมพ์ออกมา และข้อความ error ทุกอันถูก redact | `bsk fill` 0.3.2 รับค่าผ่าน `--value` เท่านั้น (ไม่มี stdin) ค่าจึงอยู่ใน argv ของ process ลูกระหว่างคำสั่งนั้นสั้น ๆ · daemon log ระดับ INFO ไม่บันทึกค่า fill |
| `authenticaterole.nl` หลังส่ง 2FA คือหน้าทางผ่าน ไม่ใช่หน้าเลือก role | ถ้า navigate ทับระหว่างนั้น login จะไม่สำเร็จ · หน้าที่ถือว่าเป็นหน้าเลือก role คือ `chooserole` เท่านั้น |
| ใช้ user automation แยกถ้าทำได้ | browser ใช้ cookie ร่วมกับคน: ถ้า `.env` เป็น user อื่น tab NetSuite ของคนจะกลายเป็น user นั้นไปด้วย · ถ้าเป็น user เดียวกันจะเตะ session กัน (§4) |

`examples/nsbsk.py` เรียกด่านนี้เองเมื่อ `ns_open()` เจอหน้า Login/2FA/SSO กลางงาน แล้วเปิดหน้าเดิมซ้ำ.

## 7. สถานะความพร้อมใช้งาน

| ใช้ได้แล้ว | ยังไม่พร้อม |
|---|---|
| QA และงานเปลี่ยนข้อมูลผ่าน `flow-runner.py` (engine ตั้งต้น) บน browser ที่คน login ไว้ — verdict `PASS` ได้ | CI gate ของ `bsk` — drift ตรวจได้เฉพาะบนเครื่อง dev (`self-test/engine2/*.sh`) |
| งานเปลี่ยนข้อมูลบน **sandbox** ด้วยสคริปต์ที่มีด่าน §3 ครบ | งานเปลี่ยนข้อมูลบน **Production** — ต้องได้คำสั่งตรงจากเจ้าของระบบทุกครั้ง |
| รันมีคนเฝ้า บน browser ของคนนั้นเอง — agent 4 ตัวพร้อมกันใน session เดียวทำงานได้ | รันไม่มีคนเฝ้า / หลายเครื่อง — ต้องมี profile เฉพาะงาน + user ของ automation + CI gate ของ `bsk` |
| Order-to-Cash ครบ loop บน **sandbox** ด้วยสคริปต์ที่มีด่าน §3 ครบ (§6.8) | รัน loop แบบเดียวกันบน Production — ห้าม จนกว่าจะมีมติเรื่อง engine ที่สองกับการเขียนข้อมูล |
| | Production ทุกกรณี |
