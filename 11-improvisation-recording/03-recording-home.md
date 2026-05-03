# Bài 11.3: Recording Guitar tại nhà

> **Prerequisite**: Module 1 (gear)
> **Thời lượng gợi ý**: 1-2 ngày setup + thực hành nhiều ngày

## 1. Mục tiêu

- Hiểu 3 cách thu âm guitar điện tại nhà: **DI**, **mic amp**, **amp sim/IR**.
- Set up DAW cơ bản (Reaper, Logic, Cubase, Studio One).
- Thu âm 1 đoạn solo có chất lượng nghe được.

## 2. Lý thuyết & thuật ngữ

- **DAW** *(Digital Audio Workstation)*: phần mềm thu âm — Reaper, Logic Pro, Pro Tools, Studio One, Ableton.
- **Audio interface**: thiết bị USB chuyển tín hiệu analog (guitar) thành digital cho DAW.
- **DI (Direct Input)**: cắm guitar trực tiếp vào interface, dùng amp sim digital cho tone.
- **Mic amp**: đặt mic trước loa amp thật, ghi tín hiệu mic.
- **Amp simulator (amp sim)**: phần mềm/plugin giả lập amp — Neural DSP, Helix Native, BIAS FX.
- **IR (Impulse Response)**: file mô phỏng âm thanh cabinet — dùng với amp sim hoặc head amp.
- **Reamp**: thu DI sạch, sau đó "đẩy" qua amp thật để thu lại tone.
- **Latency**: độ trễ giữa chơi và nghe — phải <10ms.

## 3. Setup tối thiểu

### 3.1. Hardware

```
GUITAR → CABLE → AUDIO INTERFACE → USB → LAPTOP → DAW
                                            ↓
                                        Tai nghe / Loa
```

**Audio interface entry-level** (~3-6 triệu):
- Focusrite Scarlett Solo / 2i2.
- Behringer UMC22.
- M-Audio M-Track.
- MOTU M2 (~9 triệu, pro).

**Tai nghe** (cho thu sạch):
- Audio-Technica ATH-M40x (~3 triệu).
- Sony MDR-7506 (~3 triệu).
- Beyerdynamic DT 770 PRO (~5 triệu).

**DAW miễn phí / rẻ**:
- **Reaper**: 60 USD (free trial unlimited).
- **Cakewalk by BandLab**: hoàn toàn miễn phí.
- **GarageBand** (Mac): miễn phí.

### 3.2. Software amp sim

Free / cheap:
- **Neural Amp Modeler (NAM)**: miễn phí, AI-based, rất tốt.
- **Amplitube CS**: miễn phí với 1 amp limited.
- **Native Instruments Guitar Rig 7 Player**: miễn phí.

Pro:
- **Neural DSP Archetype** series (Petrucci, Nolly, Rabea...) — ~$120/preset.
- **Helix Native**: ~$400 (powerful).
- **BIAS FX**: ~$120-200.

## 4. 3 Cách thu âm

### 4.1. Method 1 — DI + Amp Sim (khuyến nghị)

```
Guitar → Interface (DI input) → DAW → Amp Sim → Output (tai nghe)
```

**Ưu**:
- Yên tĩnh — không cần loa.
- Tone tốt với amp sim hiện đại.
- Dễ "reamp" sau (thay tone mà không thu lại).

**Nhược**:
- Cảm giác chơi không "thật" như amp.
- Cần laptop tốt (low latency).

### 4.2. Method 2 — Mic Amp

```
Guitar → Amp → Mic (SM57 placed in front) → Interface → DAW
```

**Ưu**:
- Tone "thật", có không khí phòng.
- Cảm giác chơi tự nhiên.

**Nhược**:
- Cần amp + phòng cách âm hoặc kín.
- Hàng xóm phàn nàn nếu quá to.
- Khó "edit tone" sau khi thu.

### 4.3. Method 3 — Reamp

```
Bước 1 (thu DI sạch):
Guitar → Interface (DI in) → DAW (track 1: DI)

Bước 2 (reamp):
DAW → DI box / Reamp box → Amp → Mic → Interface → DAW (track 2: amped)
```

**Ưu**:
- Thử nhiều amp/tone với cùng performance.
- Có DI sạch để remix sau.

**Nhược**:
- Phức tạp setup.
- Cần reamp box.

## 5. DAW Setup cho người mới

### 5.1. Reaper setup (recommended)

1. Cài Reaper.
2. Tạo project mới.
3. Insert track. Chọn "audio input" = guitar input của interface.
4. Insert plugin (FX) trên track:
   - Amp sim (NAM hoặc Amplitube).
5. Arm track for recording.
6. Đeo tai nghe, monitor on.
7. Hit record.

### 5.2. Buffer size & latency

Trong DAW preferences:
- **Buffer size**: 64-128 samples cho recording (latency ~3-6ms).
- **Sample rate**: 44.1kHz hoặc 48kHz.
- **Bit depth**: 24-bit.

→ Buffer cao hơn = ít latency = OK cho mixing nhưng xấu cho recording.

### 5.3. Click track

Tạo click track trong DAW:
- Tempo: BPM của bài.
- Time signature: 4/4 (default).
- Bật click trong khi thu — recording phải lock với click.

## 6. Thu âm 1 đoạn solo — workflow

### 6.1. Pre-production

1. Chọn bài / backing track.
2. Tempo? Key? Form?
3. Chuẩn bị solo (improvise hoặc compose trước).

### 6.2. Recording

1. Đặt backing track vào DAW.
2. Tạo track mới cho guitar.
3. Set tone (amp sim preset).
4. Click record, đếm 4 vào.
5. Chơi solo.
6. Stop.
7. Nghe lại — OK chưa?
8. Re-take nếu cần.

### 6.3. Punch-in (sửa nốt sai)

Nếu solo 90% OK chỉ sai 1-2 nốt:
1. Chọn vùng cần sửa.
2. Set "punch-in" và "punch-out" point.
3. Record — DAW chỉ thu trong vùng đó.
4. Chơi đoạn fix.

### 6.4. Mix cơ bản

1. **Volume balance**: solo to hơn backing track ~3-6dB.
2. **EQ**: cắt 80Hz xuống (loại rumble), cut nhẹ 200-400Hz (tránh "boxy").
3. **Compressor light**: ratio 3:1, threshold sao cho gain reduction ~3-6dB ở peak.
4. **Reverb**: thêm room/plate light.
5. **Stereo placement**: pan slight left/right nếu có 2 guitar.

## 7. Bài tập thực hành

1. **Ex 1 — Setup interface + DAW** (1 ngày): Cài đặt full chain.

2. **Ex 2 — Test recording** (30 phút): Record 30 giây chơi power chord. Nghe lại.

3. **Ex 3 — Test latency** (10 phút): Buffer 128 → chơi → có "delay"? Buffer 64 → ổn không?

4. **Ex 4 — Record 1 solo** (1-2 giờ): Backing track + solo 12-bar blues. Re-take cho đến khi "OK".

5. **Ex 5 — Mix solo** (30 phút): EQ + compressor + reverb. Compare trước-sau.

## 8. Bài hát tham khảo (study production)

**Lo-fi guitar production** (đơn giản):
- *"Black"* — Pearl Jam — guitar production rough nhưng powerful.

**High-fidelity production**:
- *"Hotel California"* — Eagles — production audiophile classic.
- *"Comfortably Numb"* — Pink Floyd — Gilmour solo: mic'd amp + room sound.

**Modern home recording**:
- Polyphia (Tim Henson) — production in-house, modern guitar.
- Plini — "Sweet Nothings" — bedroom-produced album.

## 9. Checklist hoàn thành

- [ ] Setup interface + DAW + tai nghe thành công.
- [ ] Latency < 10ms.
- [ ] Record 1 solo 12-bar.
- [ ] Mix cơ bản — volume, EQ, reverb.

## 10. Mở rộng (Optional)

- **Multi-track recording**: thu nhiều layer (rhythm + lead + texture).
- **Doubling**: thu cùng riff 2 lần, pan L+R — "wall of sound".
- **MIDI drums**: tạo backing track với MIDI drums (EZdrummer, Superior Drummer).
- **Mastering basic**: limiter cuối track, normalize, đến -14 LUFS cho streaming.

---

→ Bài tiếp: [11.4 Viết Riff & Solo](04-writing-riff-solo.md) | ← Bài trước: [11.2](02-chord-tones-outside.md) | [Module README](README.md)
