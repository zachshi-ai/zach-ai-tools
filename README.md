# 一摆成浪

**[下载一摆成浪](https://github.com/zachshi-ai/zach-ai-tools/releases/download/pendulum-wave-v1/wave.html)**

十五颗摆球一起从最右端出发，一分钟后还能一起回来吗？下载后用浏览器打开 `wave.html`，断网也能试。

1. 先用「等距剪线」，点「终点」。红色的 03 号球在 60 秒内往返约 51.45 次，还在左边。
2. 切到「按次数」，让相邻两颗球在一分钟内的往返次数相差一次。03 号球正好往返 52 次。点「半程」，8 颗在右、7 颗在左。再点「终点」，15 颗都回到最右端。
3. 保持「按次数」，把时间改成「48 秒」。要让 03 号球仍然往返 52 次，摆长需要从 33.08 厘米缩短到 21.17 厘米。

点「起点」再播放，观察波浪如何散开又合拢。点「参数表 CSV」导出每颗球的数据，或用「保存图片」留下当前画面。

这里用的是理想小角度单摆模型，画面放大了摆幅，未模拟空气阻力和摩擦。

---

# 交接相册 / Handover Album

**[下载交接相册](https://github.com/zachshi-ai/zach-ai-tools/releases/download/handover-album-v1/handover.html)**　·　**[Download Handover Album](https://github.com/zachshi-ai/zach-ai-tools/releases/download/handover-album-v1/handover.html)**

租房交接时，把同一位置的全景和近照放在一起，做成一份可打印的图文记录。工具支持中英文，下载后双击 `handover.html`，在电脑浏览器里离线使用。

另一个工具　[下载一线成像 / One Thread](https://github.com/zachshi-ai/zach-ai-tools/releases/download/one-thread-v1/one-thread.html)

## 先试四张模拟图

点「预览交接册」。厨房和卧室都有窗台，厨房的 01 和 04 放在一起，卧室的 02 和 03 放在一起。04 模糊，所以厨房窗台显示「待核实」。

1. 点「编辑照片」→「使用自己的照片」，可一次选择多张 JPG、PNG 或 WebP。
2. 填写房间和位置，同一处用相同写法。选择全景或近照，核对清晰度，只写看得清的事实。
3. 点「预览交接册」，检查标记的位置。返回「编辑照片」，缺图用「添加照片」，模糊用「补拍替换」。选择自己拍的清晰照片，重新确认清晰度并填写备注。
4. 点「打印 / 存为 PDF」，选择「另存为 PDF」。建议用 A4 纸，并关闭浏览器的页眉和页脚，避免打印本地路径。

照片在浏览器内处理，原文件不变，导入副本最长边上限为 1920 像素。清晰度由你判断，工具只按填写的信息整理。刷新或关闭页面会丢失编辑，请先导出并核对 PDF。

## Make your own photo log

Download `handover.html`, open it in a desktop browser and select **English**. Try **Preview log** with the four simulated images. The kitchen windowsill pairs 01 with 04, while the bedroom windowsill pairs 02 with 03. The blurry kitchen detail needs a retake.

1. Choose **Edit photos** → **Use my photos**. Select one or more JPG, PNG or WebP files.
2. Enter the same room and spot for matching shots. Pick **Wide** or **Detail**, check clarity yourself and record only what you can see.
3. Select **Preview log** and review the flags. Go back to **Edit photos**. Use **Add photos** for missing views or **Retake** to replace a blurry photo with a new one from your device. Check clarity and add a fresh note.
4. Select **Print / Save PDF** and choose **Save as PDF**. Use A4 and turn off browser headers and footers to keep local paths out of the PDF.

This tool runs offline and groups photos using your entries. It works with copies up to 1,920 pixels on the longest side. Your originals stay unchanged. Save and check the PDF before refreshing or closing the tab.

---

# 一线成像 · One Thread

**[下载一线成像](https://github.com/zachshi-ai/zach-ai-tools/releases/download/one-thread-v1/one-thread.html)**　·　[Download One Thread](https://github.com/zachshi-ai/zach-ai-tools/releases/download/one-thread-v1/one-thread.html)

下载后在电脑上双击 `one-thread.html`，用浏览器打开。一个文件即可运行，无需安装和登录。照片在你的浏览器里计算，不会上传。打不开下载项时，也可以点仓库顶部的 **Code → Download ZIP**，解压后双击同名文件。

## 把一张照片绕成一幅线画

1. 打开后先看视频里的猫。把进度拉回最左，点「下一步」，第一段从 1 号钉到 143 号钉，第二段从 143 号钉到 21 号钉。
2. 点「选择照片」，换成自己的照片。拖动和缩放取景框，让主体落在圆内。先试一张背景干净、光影分明的照片。
3. 选「自动适配」，先沿用 240 颗钉、3,600 段、线条深度 22、直径 40 厘米。点「计算绕线顺序」。换照片或改参数后要重新计算。
4. 点「回放」观察图像怎么出现。喜欢中间某一步，就把该步数填入「线段」后重新计算。
5. 关闭网页前，下载绕线顺序 CSV、线稿 SVG 和钉位图 SVG。用线长度只统计钉子之间的直线，绕钉和打结需要另外留量。

## English quick start

Download the HTML file above and open it in a desktop browser. It runs offline. The controls are in Chinese. Your photos stay on your device.

1. Choose a photo with **选择照片**, then drag and zoom to frame the subject.
2. Click **计算绕线顺序** to calculate a continuous path. Start with the defaults.
3. Drag the progress slider to the left and click **下一步** to step through the pins, or **回放** to animate the drawing.
4. Save the pin sequence (**绕线顺序**), the drawing (**线稿**) and the printable pin guide (**钉位图**) before closing the tab.
