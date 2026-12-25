# 视觉标定脚本模板与交付 QA 检查清单

## 1. 全量接触表与全局坐标网格标定模板

当工作区存在真实 1:1 无损抓帧（如 `1920x1080` PNG）时，用下述轻量脚本在临时目录快速生成**接触表**与**全局坐标网格图**，做到像素级（±2px）无误差标定：

```python
import os
from PIL import Image, ImageDraw

def render_global_grid(src_path: str, out_path: str, crop_rect=None, step: int = 50):
    """在原图或局部裁剪图上叠加原图全局坐标网格（黄=X，青=Y）"""
    im = Image.open(src_path).convert("RGB")
    ox, oy = 0, 0
    if crop_rect:
        ox, oy, x2, y2 = crop_rect
        im = im.crop(crop_rect)
    else:
        x2, y2 = im.size
    draw = ImageDraw.Draw(im)
    w, h = im.size

    for gx in range((ox // step) * step, x2 + 1, step):
        lx = gx - ox
        if 0 <= lx < w:
            color = (255, 255, 0) if gx % 100 == 0 else (120, 120, 0)
            draw.line([(lx, 0), (lx, h)], fill=color, width=1)
            draw.rectangle((lx + 1, 2, lx + 34, 15), fill=(0, 0, 0))
            draw.text((lx + 2, 3), str(gx), fill=(255, 255, 0))

    for gy in range((oy // step) * step, y2 + 1, step):
        ly = gy - oy
        if 0 <= ly < h:
            color = (0, 255, 255) if gy % 100 == 0 else (0, 120, 120)
            draw.line([(0, ly), (w, ly)], fill=color, width=1)
            draw.rectangle((2, ly + 1, 36, ly + 14), fill=(0, 0, 0))
            draw.text((3, ly + 2), str(gy), fill=(0, 255, 255))

    os.makedirs(os.path.dirname(out_path), exist_ok=True)
    im.save(out_path)
```

---

## 2. 模板裁剪与多帧实证规范

1. **选区原则**：
   - 避开鼠标光标、飘字、半透明聊天气泡和角色动态遮挡；
   - 尺寸适中（微图标约 `18x20` ~ `32x32`，世界静态物件约 `60x60` ~ `100x100`）；
   - 尽量保留清晰边缘与高对比度特征。
2. **实证标准**：
   - 多目标模板（如角色列表）：在含 1~N 个目标的真实帧上匹配，确认**召回率 100%、误检 0**，记录最小置信度（推荐阈值比实测最低分低 `0.10` 左右）。
   - 单目标模板（如仓库入口）：在 >=3 张不同时间/动作的真实帧上验证命中坐标偏差 <= 3px。

---

## 3. 无 GUI 离线单元测试必测项（Unit Test Gate）

所有新游脚本交付前必须附带独立 `unittest` 文件（不依赖真机窗口或真实登录态）：

- [ ] **类配置与开关契约**：`CONFIG_JOB`、目录标识、模板文件物理存在、已废弃开关（如本地 OCR）为 `False`。
- [ ] **登录态与安全红线**：`KEEP_LAUNCHER_LOGIN=True` 时登录与退出均不触发账号切换；高危弹窗（如赠礼/交易）仅点击“关闭”，绝不触碰“发送/确认交易”。
- [ ] **单服/多服与渠道路由**：扫码渠道规整（如 `qq`/`wechat`/`wx`）、内测免选服缺失参数不崩、公测多服严格校验区服表。
- [ ] **全屏与归一化顺序**：已全屏幂等跳过；窗口化时主驱动失败自动回退备用驱动；归一化严格按“全屏 → 进游戏 → 恢复默认 → 复检全屏 → 设 16:9 全屏窗口 → 返回选角”顺序执行。
- [ ] **变长实体与全资产截全**：乱序/含噪点坐标能正确排序去重；主角色与副角色各自输出的文件列表与产品文档一一对应，无漏截、无顺序错位。

---

## 4. 上线/联调前最终 QA 检查清单

- [ ] 全量 Python 文件 `python -m py_compile ...` 零报错。
- [ ] 全量新增/修改 JSON 文件 `json.load` 校验通过。
- [ ] 仓库全局注册项核对完整（OCR 参数、告警群、多目录上传、动态路径寻址、进程清理、环境路径）。
- [ ] 代码中无明文测试账号/密码、无内部调试死路径、无无关旧代码格式化 Diff。
- [ ] 若端游以管理员权限运行，已在文档与回复中明确提示使用管理员终端执行联调命令。
