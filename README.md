# AI — Anime Information

<a name="project-top"></a>

<p align="center"><img src=".github/readme-banner.svg" width="100%" alt="Agent skill / Anime — Order your anime collection"></p>

<p align="center"><a href="#guide-2">使用</a> &nbsp; · &nbsp; <a href="#guide-1">结构</a> &nbsp; · &nbsp; <a href="#guide-3">设计原则</a></p>

**专为整理本地动漫文件而生。**

An Agent Skill for organizing local anime files. It teaches an AI agent to inspect anime libraries, understand common release naming, match external subtitles, and propose safe, reviewable file operations.

这是一个 **Anime File Organization Skill**，不是播放器、媒体服务器、下载器、追番订阅管理器，也不是完整的番剧管理平台。项目以 `anime-information/SKILL.md` 和领域参考资料为核心，尽量复用 Agent、Shell、成熟解析器及媒体工具的能力。

本项目以 **Mozilla Public License 2.0 (MPL-2.0)** 发布，详见 [`LICENSE`](LICENSE)。

<a name="guide-1"></a>

## 结构

```text
Anime-Information/
├── anime-information/       # Skill directory; matches SKILL.md name
│   ├── SKILL.md
│   ├── references/
│   ├── scripts/
│   └── tests/
├── README.md
└── LICENSE
```

<a name="guide-2"></a>

## 使用

Skill 位于仓库内的 `anime-information/` 目录（与 `SKILL.md` 中的 `name` 一致）。将该目录提供给支持 Agent Skills 的 Agent，并要求它整理指定的本地动漫目录。Agent 应遵循 `anime-information/SKILL.md`：先扫描和识别，再生成完整计划；默认只预览，得到明确确认后才执行。

只读扫描脚本可独立运行：

```bash
python3 anime-information/scripts/inspect_anime.py /path/to/anime
```

脚本向标准输出生成 JSON，不修改文件，并为普通文件提供 `device` / `inode` / `nlink` 信息。若环境已安装 `anitopy`，脚本会使用它解析常见发布名；未安装时会使用保守的轻量回退解析。解析结果仅供参考。

### 如何判断扫描是否完整

清单的 `schema_version` 当前为 `1`。先检查 `root`，再看以下三个数组：

| 字段 | 应该看什么 |
| --- | --- |
| `files` | 按 `relative_path` 排序的文件、符号链接及特殊项。普通目录没有单独条目。字幕项还包含 `subtitle`。 |
| `errors` | 读取目录或获取文件属性时的错误，包含路径、错误码和消息。即使拿到了部分结果，也要单独处理这些路径。 |
| `skipped` | 设备号与扫描根目录不同而未进入的子目录，原因记为 `mount-boundary`。 |

正常输出 JSON 时，`errors` 为空返回 `0`，有错误返回 `1`。**返回 0 仍可能有跳过的目录**。无效目录参数返回 `2`，扫描中按 Ctrl+C 返回 `130`。

> Windows 上使用 Python 3.11.11 时，实测同盘普通子目录也可能出现在 `skipped` 中。遇到这种情况，请对照实际目录核实范围。可将已确认属于目标库的子目录单独作为扫描根，再检查其 `skipped`，避免把遗漏误判为缺集。

### 运行脚本测试

```bash
cd anime-information
python3 -m unittest discover -s tests -v
```

<a name="guide-3"></a>

## 设计原则

```text
Small Skill > Large Application
Domain Knowledge > Hardcoded Logic
Reuse Existing Tools > Reinvent Everything
Dry Run > Blind Automation
Filesystem First > Media Server First
```

当前项目刻意不包含 Web UI、数据库、Docker、下载器、媒体播放或媒体服务器集成。

---

<p align="center"><a href="https://github.com/100pangci">100pangci</a> &nbsp; · &nbsp; <a href="#project-top">↑ Anime-Information</a></p>
