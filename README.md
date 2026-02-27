# IBM Plex Mono SC

IBM Plex Mono 与 IBM Plex Sans SC 合并字体，支持中英文混排。

## 字体文件

### 完整版本 (merged/)
英文宽度 = 中文宽度 (等宽)

- IBMPlexMonoSC-Thin.ttf
- IBMPlexMonoSC-ExtraLight.ttf
- IBMPlexMonoSC-Light.ttf
- IBMPlexMonoSC-Regular.ttf
- IBMPlexMonoSC-Medium.ttf
- IBMPlexMonoSC-Text.ttf
- IBMPlexMonoSC-SemiBold.ttf
- IBMPlexMonoSC-Bold.ttf
- (斜体版本同样支持)

### 半宽版本 (half_merged/)
英文宽度 = 中文宽度的一半 (1:2 对齐)

- IBMPlexMonoSCHalf-Thin.ttf
- IBMPlexMonoSCHalf-ExtraLight.ttf
- IBMPlexMonoSCHalf-Light.ttf
- IBMPlexMonoSCHalf-Regular.ttf
- IBMPlexMonoSCHalf-Medium.ttf
- IBMPlexMonoSCHalf-Text.ttf
- IBMPlexMonoSCHalf-SemiBold.ttf
- IBMPlexMonoSCHalf-Bold.ttf
- (斜体版本同样支持)

## 构建

```bash
# 完整版本
bash build_fonts.sh

# 半宽版本
fontforge -script merge_half_fonts_ff.py
python post_process_half_fonts.py
```

## 版权

基于 SIL Open Font License 1.1，详见 license.txt
