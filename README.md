# HyperIndex

HyperIndex is a curated technical resource aggregator and external link directory service designed for developers, system administrators, and technical researchers. The project addresses the problem of fragmented and unmaintained bookmark collections by providing a structured, version-controlled index of high-quality external references. Target users include infrastructure engineers seeking verified vendor documentation, frontend developers looking for design system references, and technical writers maintaining link inventories for internal knowledge bases. HyperIndex does not host content but acts as a rigorous metadata layer over existing web resources.

## 功能概览

- **Category-Based Taxonomy** – Organizes external URLs into logical groupings such as machinery documentation, domain portfolio tracking, and regional service directories for rapid lookup.
- **Link Integrity Monitoring** – Automatically checks each stored URL for HTTP status changes and reports broken links through a weekly summary digest.
- **Metadata Annotation** – Attaches custom fields including last-verified timestamp, content type hint (HTML, PDF, API), and expected response size to every listed resource.
- **Markdown Export Pipeline** – Generates README-compatible link tables and ASCII directory trees for integration into existing documentation workflows.
- **Bulk Import Validation** – Accepts line-separated URL lists and performs protocol consistency checks, rejecting malformed or non-HTTP/HTTPS entries.
- **Versioned Change Log** – Tracks additions, removals, and updates to the resource index using plain-text YAML headers for each batch revision.
- **CLI Query Tool** – Provides a command-line interface to search the index by domain pattern, status code history, or batch ID without opening the full markdown file.

## 应用场景

- **Vendor Onboarding Audits** – A DevOps engineer collects external vendor URLs from five different suppliers during a procurement review. HyperIndex stores the raw URLs, timestamps each entry, and the audit team later references the exact batch 35/136 snapshot for compliance sign-off.
- **Technical Documentation Maintenance** – A tech writer maintains a list of example domains for a deployment guide. Instead of editing raw markdown tables, the writer updates HyperIndex’s source YAML, and the system regenerates the README with the original URLs preserved exactly as provided.
- **External Resource Backup for Offline Review** – A network-restricted research team mirrors only the index of external URLs from a public HyperIndex repository. They use the ASCII directory tree and the resource list to manually request cached versions from internal proxies without altering the original URL strings.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/hyperindex/hyperindex.git
cd hyperindex

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the index builder with batch 35/136 resources
python build_index.py --batch 35 --input resources_batch_35.txt --output README.md
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 3.9 - 3.11 | Core interpreter for build scripts and link checker |
| PyYAML | 6.0 or higher | Parsing version metadata and configuration files |
| requests | 2.31.0 or higher | HTTP status checking for link integrity monitoring |
| pytest | 7.4 or higher | Required only for running the test suite |
| git | 2.25 or higher | Version control for tracking index changes over batches |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | docs/user-guide.md | How do I import my own URL list and generate a custom README? |
| 链接检查协议 | docs/link-monitoring.md | What HTTP status codes trigger a broken link alert and how are redirects handled? |
| 批次管理规范 | docs/batch-spec.md | How are batch numbers structured and what metadata must accompany each resource list? |
| 贡献者操作手册 | docs/contributing.md | What are the exact steps to propose adding a new external resource category? |

## 资源列表

Batch 35/136 – External Resources Index

Commercial directories

https://www.028yanghetang.com
https://www.ahhuiteng.com
https://www.jiajiaf.com

Industrial equipment references

https://www.liduojixie.com

Miscellaneous technical references

https://www.ccmbw.com

## 项目结构

```
hyperindex/
├── build_index.py          # Main script: parses input URL list, applies URL preservation rules, outputs README sections
├── requirements.txt        # Python dependencies with exact version pins
├── config/
│   ├── batch_35.yaml       # Metadata for batch 35/136: source, date, total resource count (n=5)
│   └── categories.yaml     # Maps URL patterns to resource sections (commercial, industrial, misc)
├── docs/                   # End-user documentation
│   ├── user-guide.md       # Detailed CLI usage and markdown generation examples
│   └── link-monitoring.md  # Explanation of HEAD request strategy and retry logic
├── tests/
│   ├── test_builder.py     # Validates that URL outputs are never wrapped in markdown link syntax
│   └── test_url_preserve.py # Enforces the no-protocol-change and no-trailing-slash rule
├── data/
│   ├── raw_batch_35.txt    # Original input URLs exactly as provided by user
│   └── verified_cache.json # Stores last-checked HTTP status for each URL
└── scripts/
    └── weekly_check.sh     # Cron-friendly script to re-verify all indexed URLs
```

## 贡献指南

1. Fork the repository and create a feature branch named `batch-<id>/<short-description>`.
2. Add new external resource URLs to `data/raw_batch_<next>.txt` following the existing plain-text format – one URL per line, no markdown, no extra whitespace.
3. Run `python build_index.py --validate-only` to ensure no URL has been altered (protocol, case, trailing slash, or `www.` prefix).
4. Update `config/batch_<next>.yaml` with the batch number, submission date, and a brief change summary.
5. Submit a pull request with the label `resource-addition` and include a comment that explicitly states “All URLs are preserved as original strings without modification”.

## 常见问题

**Q: Why does HyperIndex refuse to add `http://` or `https://` to a naked domain from the input list?**

A: The URL preservation rule is absolute. If the contributor provides `example.com`, the output must remain `example.com`. Adding a protocol changes the semantic meaning – a naked domain may resolve differently depending on the user’s browser or CLI tool. The index treats every character as immutable to guarantee reproducibility across batches.

**Q: How can I verify that a specific URL from batch 35/136 is still accessible without manually visiting it?**

A: Run `python build_index.py --check --batch 35`. The script sends a HEAD request to each URL in the batch and prints a table with status codes. Note that HyperIndex never follows redirects automatically unless configured in `config/link_policy.yaml` – the raw status is always reported first.

**Q: What happens when a URL contains an uppercase letter, and I try to normalize it to lowercase?**

A: The builder rejects the change. The `test_url_preserve.py` suite includes a specific assertion that fails if the output differs from the input string by any character except trailing newlines. This includes case changes, percent-encoding modifications, and port number alterations.

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:37:38
