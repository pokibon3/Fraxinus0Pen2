# Fraxinus0Pen2

ワイヤー駆動のペンプロッター Fraxinus0Pen（CoreXY）を、GT2 3mm ベルト駆動に作り直したもの。

- 設計の詳細・部品表・組立の順：[REQUIREMENTS.md](REQUIREMENTS.md)
- 組立図（SolidCraft）：`Fraxinus0Pen2/Fraxinus0Pen2_belt_assy.sc`
- 印刷部品：`Fraxinus0Pen2/stl/`

## Klipper の設定変更（必須）

ワイヤーのリールから GT2 20 歯プーリーに替わるので、X と Y の `rotation_distance` を **40** に変更する。

対象ファイル：ESP32Klipper の `config/fraxinus0pen_penplotter.cfg`

```ini
[stepper_x]
rotation_distance: 40   # GT2 20歯 × 2mm ピッチ = 40mm/回転（旧：リール 47.5）

[stepper_y]
rotation_distance: 40   # GT2 20歯 × 2mm ピッチ = 40mm/回転（旧：リール 47.5）
```

- 理由：GT2 ベルトはプーリー 1 回転で 歯数 × ピッチ ＝ 20 × 2mm ＝ 40mm 進む。リールの 47.5 のままだと、移動量が 47.5 / 40 ＝ 約 1.19 倍に大きくずれる
- `[stepper_z]` はベルト化と関係ないので変えない
- `position_max`（X 110、Y 160）はそのままでよい。X は ±55.5 の範囲で干渉がないことを確認済み
- 変更後は、X と Y を 100mm 動かして実際の移動量を測り、ずれがないことを確かめる
- センサーレスホーミング（`driver_SGTHRS`）は駆動の負荷が変わるので、ホーミングが不安定なら調整し直す
