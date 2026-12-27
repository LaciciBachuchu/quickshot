# QuickShot

A tiny macOS menu bar screenshot tool. Press the hotkey (or click the icon), **drag to select, release to capture** — no resizing a selection box afterwards. Right-click captures the window under the cursor or the current display when the pointer is over empty desktop space.

一个极简的 macOS 菜单栏截图工具：按快捷键（或点图标）就出十字光标，**直接拖动框选，松手即截图**，不用再调整选框。右键截取鼠标下的窗口，在桌面空白处右键则截取鼠标所在的整块屏幕。

## Features / 功能

- **Left-drag** selects a region, **right-click** captures the window under the cursor or the current display. Window captures include covered parts and nearby menus, with no shadow. `Esc` cancels
  左键拖动框选区域，右键截取完整窗口（含被遮挡的部分和窗口旁的菜单，不带阴影）或当前整块屏幕，Esc 取消
- Captures open menus, dropdowns and popovers: the moment you press the hotkey every screen is frozen with ScreenCaptureKit, the overlay shows that frozen image and the result is cropped from it. The overlay never takes focus, so other apps' menus stay open
  能截到展开的菜单、下拉框、弹出框：按下快捷键的瞬间用 ScreenCaptureKit 把每块屏幕冻结下来，选区遮罩显示这张冻结画面，结果从中裁剪；遮罩不会抢焦点，别的 App 的菜单不会被关掉
- A Liquid Glass hint follows the cursor; the window under the cursor gets a Liquid Glass outline that glides between windows (macOS 26+). The rest of the screen is left untouched.
  光标旁跟随液态玻璃提示；鼠标下的窗口用一整圈液态玻璃轮廓标出，切换窗口时轮廓滑过去（macOS 26+），屏幕其他地方不变暗
- Global hotkey, default `⌘⇧2`, customizable in Settings (no Accessibility permission needed)
  全局快捷键，默认 `⌘⇧2`，可在「设置…」里自定义（不需要辅助功能权限）
- Saved to `~/Pictures/Screenshots/` and copied to the clipboard (PNG)
  保存到 `~/Pictures/Screenshots/` 并复制到剪贴板（PNG）
- Floating thumbnail in the bottom-right: drag it into any app, right-click to delete, click to annotate
  右下角缩略图：可直接拖进其他 App，右键删除，单击打开标注
- Annotation window: pen / rectangle / ellipse / arrow / mosaic / text, 6 colors, 3 widths, `⌘Z` undo / `⌘⇧Z` redo (also toolbar buttons) — every stroke is synced to the clipboard and the file immediately; `⌘⌫` moves the screenshot to the Trash
  标注窗口：画笔 / 矩形 / 椭圆 / 箭头 / 马赛克 / 文字，6 种颜色、3 种粗细，⌘Z 撤销 / ⌘⇧Z 重做（工具栏也有按钮），每一笔实时同步到剪贴板和文件；⌘⌫ 删除（移到废纸篓）
- The editor supports pinch or mouse-wheel zoom, right-drag to pan, toolbar zoom controls, and Reveal in Finder. Click the zoom percentage to fit the window, or double-click it to enter a custom value
  编辑器支持捏合或鼠标滚轮缩放、右键拖动画布、工具栏缩放按钮，以及「在访达中打开」。单击倍率恢复为适合窗口，双击可输入自定义倍率
- Text: click to drop an anchor; a text box with a leader line appears for typing. Drag the box to move it, drag its corner to resize, double-click to edit again. Color follows the selected color, size follows thin / medium / thick
  文字：点一下放锚点，旁边出现带引线的文本框直接输入；拖动文本框移动，拖右下角调整大小，双击再次编辑；颜色跟随当前颜色，字号跟随粗细档位
- Mosaic: drag to smear a pixelated brush over sensitive content; brush size follows the thin / medium / thick setting
  马赛克：按住拖动涂抹打码，笔刷大小跟随细 / 中 / 粗三档
- Launch at login (toggle in the menu)
  开机自动启动（菜单里勾选）

## Build / 安装

Requires the Xcode command line tools (`xcode-select --install`). Liquid Glass effects need macOS 26 or later; older systems fall back to a blur material.

需要 Xcode 命令行工具。液态玻璃效果需要 macOS 26 及以上，旧系统会退回毛玻璃。

```bash
./setup-signing.sh   # once: creates a local code-signing certificate in your login keychain
                     # 只需一次：在登录钥匙串里生成本机签名证书
./build.sh
```

`setup-signing.sh` keeps the app's code signature identical across rebuilds, so the Screen Recording permission survives every rebuild. Without it the build is ad-hoc signed, and macOS asks for the permission again after each rebuild.

`setup-signing.sh` 让每次编译出来的签名身份保持不变，屏幕录制权限授权一次就一直有效；不运行的话会用临时签名，每次重新编译都要重新授权。

This builds and installs `~/Applications/QuickShot.app` and launches it. On the first capture, allow QuickShot under **System Settings → Privacy & Security → Screen & System Audio Recording**.

会编译并安装到 `~/Applications/QuickShot.app` 并启动。首次截图时按提示在「系统设置 → 隐私与安全性 → 屏幕与系统录音」中允许 QuickShot。

## Performance notes / 性能说明

The freeze-frame uses `SCScreenshotManager.captureImage(in:)` (~30 ms, about half of a filtered display capture). It can't exclude QuickShot's own windows, so the overlay is put in place fully transparent and revealed together with the frozen image: about 70 ms from hotkey to overlay in practice.

冻结画面用 `SCScreenshotManager.captureImage(in:)`（约 30ms，不到排除窗口的整屏拍法的一半）。它不能排除 QuickShot 自己的窗口，所以遮罩先透明就位，拍完和冻结画面一起显示：实测从按快捷键到遮罩出现约 70ms。

The selection overlay is built once at launch and reused, all moving parts are plain `CALayer`s composited on the GPU, and the glass outline is animated with layer transforms (the glass shape is recomputed once it settles). Settings has an option to recompute the glass shape on every frame instead — more accurate highlights, more CPU.

选区遮罩启动时建好并复用；动画全部用 GPU 合成的普通图层；玻璃轮廓移动时用图层变换，停稳后再按真实尺寸重算。设置里可以打开“移动时实时重算玻璃形状”，边缘高光更准，但更耗 CPU。

## License

MIT
