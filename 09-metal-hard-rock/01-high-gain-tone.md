# Bài 9.1: High-gain Tone — Gain Staging, EQ Tight, Noise Gate

> **Prerequisite**: Bài 1.4
> **Thời lượng gợi ý**: 30-45 phút setup × 3-5 ngày

## 1. Mục tiêu

- Set up tone metal "tight" và "punchy".
- Hiểu **gain staging** — tránh "mush" tone.
- Sử dụng EQ và noise gate để kiểm soát noise + bleed.

## 2. Lý thuyết & thuật ngữ

- **High-gain tone**: tone metal — gain rất cao, distortion mạnh, sustain dài.
- **Gain staging** *(staging gain)*: cách phân bổ gain qua nhiều tầng (boost pedal → distortion → amp gain) để tone "tight" không "mush".
- **Tight tone**: tone rõ ràng từng nốt, không "rò" giữa các chord.
- **Mush / Mud**: tone bị "đục", không nghe rõ chord — thường do bass quá nhiều + gain quá cao.
- **Noise gate** *(cổng nhiễu)*: cắt tín hiệu dưới ngưỡng → loại bỏ hum, hiss khi không chơi.
- **Mid-scoop**: cắt mid (giảm 500-1000Hz) — tone metal "scooped" cổ điển.
- **Mid-boost**: tăng mid — tone "cắn" hơn, "cut through mix".

## 3. Setup high-gain

### 3.1. Signal chain cho metal

```
GUITAR → Tube Screamer (boost) → Distortion → Amp Gain Channel → EQ → Noise Gate
```

→ **Tube Screamer (TS-9, TS808)**: dùng làm "boost" cho amp distortion. Gain trên TS thấp (10-25%), level cao (75%+) → đẩy distortion amp tighter.

### 3.2. Cài đặt amp gain channel

```
Gain:    7-9     ← cao nhưng không max
Bass:    4-5     ← cẩn thận, bass cao = mush
Mid:     5-7     ← scoop hoặc boost tùy thể loại
Treble:  6-7     ← rõ note
Presence: 5-7    ← chi tiết "cắn"
```

### 3.3. EQ chỉnh chuyên cho metal

#### Mid-scooped tone (Metallica-style)
```
Bass:    7
Mid:     2-3   ← scoop mạnh
Treble:  7
```
→ Tone "Bay Area thrash" — sát thủ đến tai nhưng "khó cut" trong band mix.

#### Mid-boosted tone (modern metal — Periphery, Devin Townsend)
```
Bass:    5
Mid:     7-8   ← boost
Treble:  6
Presence: 6
```
→ Tone "cắt qua" trong mix — mọi nốt rõ.

→ **Khuyến nghị**: mid-boost nếu chơi band, mid-scoop nếu solo home.

## 4. Gain Staging chi tiết

### 4.1. Tube Screamer + amp gain (kỹ thuật cổ điển)

TS settings:
```
Drive (gain): 0-10% (gần như không gain)
Tone:         50%
Level:        70-80%
```

→ TS không thêm distortion, chỉ "boost" tín hiệu vào amp + cắt bass (TS có midhump natural ở ~700Hz).

→ Kết quả: amp distortion "tighter" vì:
1. Tín hiệu mạnh hơn → đẩy preamp vào "saturation".
2. Bass đã được TS cắt → less mush.
3. Mid được TS boost → hợp với mid của amp.

### 4.2. Pedal distortion (alternative)

Nếu amp không có high-gain channel, dùng distortion pedal:
- **Boss DS-1**: classic, đa năng.
- **Boss MT-2 Metal Zone**: metal-specific, mid-scoop pre-built.
- **Pro Co Rat**: fuzz-distortion lai, brutal.
- **MXR Fullbore Metal**: super high-gain.

→ Gain pedal: 60-80%. Đặt trước amp clean channel.

## 5. Noise Gate

### 5.1. Vai trò

- Loại bỏ hum (60Hz hum), hiss khi không chơi.
- Cần thiết khi gain > 7 — không có gate = noise floor cao.

### 5.2. Cài đặt

- **Threshold**: -40 đến -60dB (chỉ cắt noise, không cắt nốt nhỏ).
- **Attack**: nhanh (~1ms) — gate "mở" ngay khi có note.
- **Release**: vừa (50-200ms) — không cắt sustain.

→ Pedal recommend: **Boss NS-2**, **MXR Smart Gate**, **ISP Decimator** (tốt nhất, đắt).

### 5.3. Vị trí trong signal chain

```
GUITAR → noise gate trigger → distortion → noise gate output → amp
```

→ Noise gate dùng "4-cable method" để trigger từ guitar clean (không bị fooled bởi distortion noise).

## 6. Test Tone "Tight"

### 6.1. Bài test 1 — Power chord chuyển nhanh

```
       E5    A5    E5    A5
e|--------------------------|
B|--------------------------|
G|--------------------------|
D|---9-9---7-7---9-9---7-7---|
A|---7-7---7-7---7-7---7-7---|
E|---0-0---5-5---0-0---5-5---|
   PM PM PM PM PM PM PM PM
   BPM 140
```

→ Chord chuyển ở 16th note BPM 140. Nếu nghe "mush" → bass quá nhiều, hoặc gain quá cao. Nếu nghe rõ từng chord → tone tight.

### 6.2. Bài test 2 — Single note alternate picking

```
E|---5-7-5-7-5-7-5-7-5-7-5-7-5-7-5-7---|
   16th BPM 140
```

→ Mỗi nốt rõ, đều âm lượng → tone OK.

### 6.3. Bài test 3 — Silence test

Chơi 1 chord, mute tay, không chơi gì. Có hum/hiss không?
→ Có → cần noise gate.

## 7. Bài tập thực hành

1. **Ex 1 — Cài đặt amp metal** (15 phút): Theo công thức Bài 3.2. Test với power chord E5.

2. **Ex 2 — Boost với TS** (10 phút): Bật TS với cài đặt Bài 4.1. So sánh trước-sau.

3. **Ex 3 — Mid-scoop vs mid-boost** (15 phút): Test 2 settings, đánh giá khả năng "cut" trong band mix bằng cách hát lên cùng.

4. **Ex 4 — Setup noise gate** (10 phút): Bật/tắt noise gate, chú ý hum.

5. **Ex 5 — Tight test** (15 phút): Bài 6.1. Tăng dần BPM. Mục tiêu BPM 140 chord chuyển 16th vẫn rõ.

## 8. Bài hát / Album tham khảo (study tone)

**Mid-scoop classic**:
- Metallica *Master of Puppets* — "Bay Area scooped"
- Pantera — Dimebag scooped + bright

**Mid-boost modern**:
- Periphery — cuts through dense mix
- Devin Townsend — wall of sound
- Misha Mansoor (Periphery) tone tutorials

**Doom / sludge** (different tone):
- Black Sabbath — gain vừa, bass nhiều
- Sleep — fuzz heavy

## 9. Checklist hoàn thành

- [ ] Set up amp metal preset thành công.
- [ ] Hiểu vai trò TS boost.
- [ ] Test power chord BPM 140 nghe tight.
- [ ] Noise gate cắt được hum khi không chơi.

## 10. Mở rộng (Optional)

- **Amp sim**: Neural DSP Nolly / Petrucci / Gojira — modern metal tones.
- **IR (Impulse Response)**: thay cabinet — Mesa OS, Mesa Recto, Engl.
- **5150 / Mesa Boogie / Engl**: amp metal cổ điển — đầu tư cao.
- **Re-amping**: ghi DI sạch trước, thử nhiều amp sau.

---

→ Bài tiếp: [9.2 Tight Palm Mute & Gallop Rhythm](02-tight-pm-gallop.md) | [Module README](README.md)
