# Typer - 打字练习游戏

一个基于 Python / Tkinter 的英文打字练习游戏，功能类似 Mac 平台的 "Typing Master 3"。

---

## 功能概览

| 功能 | 说明 |
|---|---|
| **分级课程** | 8 大分类 20+ 课，从基本键位到段落速度测试循序渐进 |
| **实时统计** | WPM（每分钟字数）、准确率、用时实时更新 |
| **字符级反馈** | 正确字符绿色、错误红底高亮、当前字符黄色光标、未输入灰色 |
| **虚拟键盘** | 在屏幕键盘上实时高亮提示下一个要按的键 |
| **进度条** | 直观显示当前课程完成度 |
| **结果评级** | 完成后展示完整统计，并根据 WPM 和准确率给出评级 |
| **课程随机** | 每课包含多个文本段落，随机抽取，可反复练习 |

### 课程列表

1. **基本指法 — 基本键位** — ASDF JKL; Home Row
2. **基本指法 — 上排键位** — QWERTYUIOP Top Row
3. **基本指法 — 下排键位** — ZXCVBNM Bottom Row
4. **基本指法 — 组合练习** — 全键盘字母混合
5. **单词练习 — 常用短词** — 2-4 字母高频词
6. **单词练习 — 长词与高频词** — 5 字母以上词汇
7. **句子练习** — 从简单到复杂的英文句子 + 名言警句
8. **段落练习** — 英文短文和长段落
9. **数字与符号练习** — 数字和标点符号
10. **速度测试** — 30 秒 / 60 秒高强度测试

---

## 环境要求

- **Python 3.11+**（推荐 3.12 / 3.13）
- **Tkinter**（Python GUI 标准库，需单独安装）

### 安装 Tkinter

**macOS（Homebrew）：**
```bash
brew install python-tk@3
```

**Ubuntu / Debian：**
```bash
sudo apt install python3-tk
```

**Fedora：**
```bash
sudo dnf install python3-tkinter
```

---

## 启动方式

### 方式一：启动脚本（推荐）

```bash
cd game_typewriter
chmod +x run.sh    # 首次需要赋予执行权限
./run.sh
```

启动脚本会自动寻找支持 tkinter 的 Python 环境。

### 方式二：直接运行

```bash
cd game_typewriter
python3 main.py
```

如果系统默认 Python 不支持 tkinter，可指定路径：

```bash
# macOS Homebrew 安装的 Python
/opt/homebrew/bin/python3.13 main.py
```

---

## 操作说明

| 按键 | 功能 |
|---|---|
| **字母/数字/符号键** | 输入当前字符 |
| **Backspace** | 回退到上一个字符 |
| **Tab** | 忽略（不会切换焦点） |

- 必须输入正确的字符才能前进到下一个
- 错误按键会被记录，该字符显示为红色
- 课程全部输入正确后自动弹出结果页

---

## 项目结构

```
game_typewriter/
  main.py          # 程序入口
  typing_game.py   # 游戏核心逻辑（UI、键盘、统计）
  lessons.py       # 全部课程内容数据
  run.sh           # 一键启动脚本
  README.md        # 本文件
```

---

## 评分标准

| WPM | 准确率 | 评级 |
|---|---|---|
| ≥ 70 | ≥ 95% | 优秀! 你是打字高手! |
| ≥ 50 | ≥ 90% | 很好! 继续保持! |
| ≥ 35 | ≥ 85% | 不错! 还有提升空间. |
| ≥ 20 | — | 继续加油! 勤加练习会更好. |
| < 20 | — | 慢慢来, 准确比速度更重要. |

*WPM 标准公式：WPM = (正确按键数 ÷ 5) ÷ 用时(分钟)*

---

## 常见问题

**Q: 启动提示 "ModuleNotFoundError: No module named '\_tkinter'"**

A: Tkinter 未安装，请参考上方"安装 Tkinter"部分。

**Q: 窗口显示但无法输入**

A: 点击窗口使其获得焦点，然后开始打字。

**Q: 能自定义课程文本吗？**

A: 可以。编辑 `lessons.py` 文件，在对应课程的 `"texts"` 数组中添加或修改文本内容即可。

---

## 许可

MIT License


## 核心规律

```
1. 短元音（闭音节） — 辅音夹住的元音读短音
cat, dog, big → a 读 /æ/, o 读 /ɒ/

2. 长元音 / Magic E（开音节） — 词尾不发音的 e 让前面的元音"说自己的名字"
cake → a 读 /eɪ/, kite → i 读 /aɪ/

3. 元音组合 — 两个元音在一起，"第一个说话，第二个闭嘴"
ai/ay → /eɪ/（train, day）
ea/ee → /iː/（read, see）
oa → /əʊ/（boat）
oo → /ʊ/ 或 /uː/（book, moon）

4. R 控元音 — r 前面的元音被 r "染色"
ar → /ɑːr/（car）, er/ir/ur → /ɜːr/（her, bird, turn）

5. 辅音组合 — 固定发音
sh → /ʃ/, ch → /tʃ/, th → /θ/ 或 /ð/
ph → /f/, wh → /w/, ck → /k/
```