# AGENTS.md

## 版本号维护

版本号只在 `recipe/meta.yaml` 顶部设置一次：

```jinja
{% set version = "x.y.z" %}
```

`package.version` 和 `source.url` 必须引用该变量，不得硬编码：

```yaml
package:
  name: bioat
  version: "{{ version }}"

source:
  url: https://files.pythonhosted.org/packages/source/b/bioat/bioat-{{ version }}.tar.gz
  sha256: "..."
```

升级版本时只需修改这一行版本号，以及对应的 `sha256`。`sha256` 取自 PyPI 上该版本 sdist 的哈希值。

不要在其它位置单独写版本号。若版本号与变量不一致，会出现下载旧版本 tarball、用新版本哈希校验的情况，CI 报 `SHA256 mismatch`。
