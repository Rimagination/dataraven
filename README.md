<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/brand/dataraven-crow-only.webp" alt="DataRaven" width="284">
</p>

<div align="center">

# 🦅 DataRaven | 数鸦

**简体中文** · [English](./README.en.md)

**[打开数鸦](https://dataset.scansci.com/)**，从 Zenodo、Figshare 等仓储和数据期刊中检索科研数据集，按年份筛选，查看来源并导出引用。

</div>

## 快速开始

试着查找研究城市热岛的卫星温度数据。复制以下检索词，先只勾选“公开数据文件”。

```text
urban heat island satellite temperature
```

打开一个候选记录，在来源页面检查研究区域、观测时间和空间分辨率。若结果太宽泛，可加上城市名或限定年份。

## 按任务选来源

| 目标 | 选择的类型 | 下一步 |
| --- | --- | --- |
| 找可复用的数据文件 | 公开数据文件 | 在 Zenodo、Figshare、Dryad、PANGAEA 或 ScienceDB 等仓储核对版本与许可 |
| 了解采集过程与质量控制 | 数据期刊 | 重点看 *Scientific Data*、*Earth System Science Data*、*Big Data Research* 等期刊中的数据说明 |
| 了解其他人如何使用数据 | 综合学术期刊 | 按相关性或引用数排序，回到论文中查看方法 |

查找中文资源时还可使用 Findata 和国家数据局的快捷入口。

## 引用与限制

可复制 GB/T 7714、APA 引用或 BibTeX 条目。引用前核对作者、年份和 DOI，尤其要区分数据集本身与介绍它的论文。是否可以下载、再利用和再发布，以原始数据记录中的条款为准。

## 实现与部署

[`index.html`](index.html) 使用 HTML5、原生 JavaScript 和通过 CDN 加载的 Tailwind CSS，在 GitHub Pages 上作为静态站点发布。浏览器直接向第三方数据服务发送查询。DataCite 提供仓储记录，OpenAlex 检索论文，数据期刊筛选使用来源名单，Crossref 用于近期数据文章。

## 作者与许可

Liang Ren · 清华大学 · [rl23@mails.tsinghua.edu.cn](mailto:rl23@mails.tsinghua.edu.cn)

项目代码采用 MIT 许可。数据集各有自己的使用条件。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fdataraven&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fdataraven&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fdataraven&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/dataraven">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fdataraven&type=date&legend=top-left)
