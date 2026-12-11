# 🏃‍♂️ LZURunningHelper

**兰大悦跑圈智能助手**

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

_让跑步打卡变得更简单、更智能_

---

## 📘 项目简介

本项目改写自 [PKURunningHelper](https://github.com/RinCloud/PKURunningHelper)，在原基础上适配兰州大学校园跑步路径。

> 鉴于本校二手群中有人使用类似项目盈利，打着人工代跑的旗号，实际上利用虚拟定位提供路径严重偏差的低劣服务，因此将这个自己用的小工具开源。

---

## ✨ 功能特性

| 功能             | 描述                                   |
| ---------------- | -------------------------------------- |
| 🔐 **多账号管理** | 一个配置文件管理多个账号，手机号登录（支持短信验证码） |
| 📊 **进度可视化** | Rich 库美化输出，实时显示总进度条      |
| ⚙️ **灵活配置**   | 支持多配置文件切换（早晚不同配置）     |
| ⏰ **定时任务**   | 支持每日自动运行                       |
| 🎯 **智能调度**   | 账号间隔执行，防止 API 限流            |
| 🎨 **交互友好**   | 彩色输出、表格选择、清晰状态提示       |

---

## 🚀 环境配置

> **推荐 Python 3.9+**
>
> 若已有 Python 3.9 环境，可跳过以下安装步骤。

### 🧩 方式一：pip 安装（**入门推荐 ✅**）

1. 从官网下载 [Python 3.9.x](https://www.python.org/ftp/python/3.9.13/python-3.9.13-amd64.exe)
2. 安装时请务必勾选 **“Add Python 3.9 to PATH”**
   ![Python 安装路径示例](images/image.png)
3. 克隆项目并进入目录：

    ```bash
    git clone https://github.com/TarikVon/LZURunningHelper.git
    cd LZURunningHelper
    ```

4. 创建虚拟环境（仅限 CMD）：

    ```bash
    "%LOCALAPPDATA%\Programs\Python\Python39\python.exe" -m venv .venv
    ```

5. 激活虚拟环境：

    ```bash
    .\.venv\Scripts\activate.bat
    ```

6. 安装依赖：

    ```bash
    pip install -r requirements.txt
    ```

---

### 🧠 方式二：UV 包管理器（**进阶推荐 ✅**）

若你使用 [UV](https://github.com/astral-sh/uv) 包管理器，可一键同步依赖：

```bash
git clone https://github.com/TarikVon/LZURunningHelper.git
cd LZURunningHelper

uv sync
python main.py
```

---

## 🪄 使用指南

### ⚙️ 账号配置

1. 编辑 `config.json` 文件：

    ```json
    {
        "Base": {
            "APP": "Joyrun",
            "debug": false,
            "account_interval": 5
        },
        "accounts": [
            {
                "name": "账号1",
                "Phone": "13800138000",
                "Password": "123456",
                "record_type": "random",
                "distance": 4.8,
                "pace": 4.55,
                "stride_frequncy": 176
            }
        ]
    }
    ```

2. 运行：

    ```bash
    python main.py          # 只有一个账号时直接运行，多个账号时交互选择
    python main.py -i 0     # 指定第 0 个账号
    python main.py -a       # 批量执行所有账号
    ```

3. 若控制台输出：

    ```plaintext
    [DEBUG] joyrun, 2025-05-01 02:37:20, response.json = {
        "ret": "0",
        "msg": "发布成功",
        ...
    ```

    表示上传成功，可前往悦跑圈 APP 验证。

---

### 🔑 登录说明

本项目使用 **手机号 + 密码** 登录悦跑圈（不再使用学号邮箱）。

1. 密码登录成功后，`sid` / `uid` 会按手机号分别缓存到 `cache/Joyrun_LoginInfo_<手机号>.json`，后续运行直接复用，无需重新登录。
2. 若服务端判定为 **新设备登录**（`ret=41998`），程序会自动向 `Phone` 对应的手机号发送短信验证码，在终端输入即可完成登录。
3. **每个手机号在本机首次运行都需要输入一次验证码**，建议先用 `-i` 逐个登录：
   ```bash
   python main.py -i 0
   python main.py -i 1
   ```
4. 非交互环境（如定时任务）可通过环境变量 `JOYRUN_SMS_CODE` 直接传入验证码；若短信发送失败，可先在悦跑圈 App 触发验证码，再手动输入。
5. `cache/` 目录已被 `.gitignore` 忽略，登录缓存不会被提交。

---

### 💻 基本命令

```bash
python main.py           # 默认执行
python main.py -a        # 运行所有账号
python main.py -i 0      # 指定账号
python main.py -f config.morning.json  # 使用早晨配置
python main.py -c        # 查看配置
```

---

### 🧾 配置参数说明

| 参数               | 说明             | 可选值                   |
| ------------------ | ---------------- | ------------------------ |
| `name`             | 账号备注名       | 自定义，仅用于显示       |
| `Phone`            | 手机号           | 必填，须为该账号绑定号码，用于登录/接收验证码 |
| `Password`         | 密码             | 必填                     |
| `record_type`      | 跑步路径         | dongcao / xicao / random |
| `record_number`    | 路径序号         | 0 表示随机，1-N 表示第 N 条 |
| `distance`         | 跑步距离         | 2.0 - 10.0               |
| `pace`             | 配速             | 4.0 - 6.0                |
| `stride_frequncy`  | 步频             | 160 - 190                |
| `account_interval` | 账号间隔执行时间 | 3 - 10 秒                |

> `distance` 请按学校打卡要求设置；`Phone` 为空时程序会直接报错提示补全。

---

## ⏰ 定时任务设置

### Linux / Mac

```bash
chmod +x auto_run.sh
crontab -e
```

### Windows

1. 打开“任务计划程序”
2. 创建基本任务
3. 设置触发时间：9:00 / 19:00
4. 操作：

    - 程序：`python.exe`
    - 参数：`main.py -f config.morning.json -a`

---

## 🏃‍♀️ 自定义跑步路径

跑步路径文件在 `Joyrun/data/` 路径下，格式为：

```
[
    [纬度1, 经度1], 
    [纬度2, 经度2],
    ...
]
```

悦跑圈底层调用的是高德地图 API，所以需要使用高德地图坐标拾取器获取跑步路径经纬度：
[https://lbs.amap.com/tools/picker](https://lbs.amap.com/tools/picker)

注意高德地图复制的经纬度格式是 `[经度, 纬度]`，
而本软件所使用的经纬度格式为 `[纬度, 经度]`，
需要经纬度互换以及去除小数点（可以编写程序实现修改）。

---

## 🎬 功能演示

### 🔁 多账号批量执行

```
开始执行所有账号（共 3 个）
(1/3) 正在执行账号: 小王
✓ 上传成功
等待 5 秒后执行下一个账号...
```

### 📂 不同配置文件切换

```bash
python main.py -f config.morning.json -a
python main.py -f config.evening.json -a
```

### 💡 高级功能

-   🧭 自定义路径 (`Joyrun/data/`)
-   🧪 调试模式 (`"debug": true`)
-   🕓 多账号间隔执行（防限流）
-   🗂️ 多配置文件适配早晚任务

---

## ❓ 常见问题 FAQ

<details>
<summary><b>Q: 配置文件未找到？</b></summary>
A: 本项目只读取 `config.json`（`config.ini` 为旧格式，已不再使用）。确认 `config.json` 存在且为合法 JSON，可用 `python main.py -c` 检查。
</details>

<details>
<summary><b>Q: 提示「账号 xxx 未配置手机号」？</b></summary>
A: 在 `config.json` 中为对应账号填写 `Phone`（该账号绑定的手机号，11 位，不要带 `+86`）。
</details>

<details>
<summary><b>Q: 登录失败或提示需要验证码？</b></summary>
A: 本工具优先用 **手机号 + 密码** 登录。若服务端返回 `ret=41998`（新设备登录限制），会自动向你配置的 `Phone` 发送短信验证码，在终端输入即可完成登录。登录成功后会按手机号缓存 sid（`cache/Joyrun_LoginInfo_<手机号>.json`），之后的运行无需再次输入验证码。

- **每个手机号在本机首次运行都需要输一次验证码**，建议先用 `-i` 逐个登录；
- 若返回 `ret=41006 Verification code error`，说明验证码错误或已过期，重跑命令会重新发送；
- 非交互环境（如定时任务）可通过环境变量 `JOYRUN_SMS_CODE` 传入验证码；
- 若短信发送失败，可先在悦跑圈 App 触发一次验证码，再手动输入。

> 首次登录（或换设备后）建议用单账号方式运行，避免多账号进度条干扰验证码输入：
>
> ```bash
> python main.py -i 0
> ```
</details>

<details>
<summary><b>Q: 定时任务无效或卡住？</b></summary>
A: 检查 crontab / 任务计划程序中的解释器与工作目录是否正确；另外定时任务属于非交互环境，若登录缓存失效触发验证码，进程会等待输入而卡住。建议先手动运行一次完成登录，或配置环境变量 `JOYRUN_SMS_CODE`。
</details>

<details>
<summary><b>Q: 如何避免被检测？</b></summary>
A:
- 账号间隔 ≥ 5 秒；
- 使用 random 路径；
- 合理设置配速与距离。
</details>

---

## 📄 许可证与贡献

本项目基于 **MIT License** 开源。
欢迎提交 Issue 与 Pull Request！

> 若发现问题，请提交 issue，将在第一时间修复。

---

## 🙏 致谢

-   原项目：[PKURunningHelper](https://github.com/RinCloud/PKURunningHelper)
-   感谢所有贡献者的维护与改进！

---

## ⚠️ 免责声明

本项目仅供学习与交流使用。
请遵守学校相关规定，使用本工具产生的任何后果由使用者自行承担。

---

<div align="center">

⭐ **若项目对你有帮助，请给个 Star！**

Made with ❤️ for LZU Students

</div>
