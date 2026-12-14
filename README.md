# P06 · Visits to perfect powers on Collatz paths with varying exponents

**Collatz 轨道上的变指数完全幂**

Consolidated draft · 合并草稿

[PDF](P06.pdf)　[TeX](main.tex)　[Code · 复算程序](checks/)　[Collection · 九篇合稿](https://github.com/zhouzhenxie/collatz-ab/blob/main/PAPERS.md)

Let $y$ be the first odd value of a positive Collatz trajectory and set $W=N+\ln y$. Among the first $N$ odd terms, at most $O(W/\ln(2W))$ distinct values are perfect powers. This count allows different exponents and counts repeated values once. A stronger estimate for a fixed infinite A/B path is conditional on its existence.

设一条正整数 Collatz 轨道的首个奇数为 $y$，记 $W=N+\ln y$。在前 $N$ 个奇数项中，互不相同的完全幂至多有 $O(W/\ln(2W))$ 个。指数可以变化，同一数值只计一次。文中针对固定无限 A/B 路径的更强估计以该路径存在为前提。

## Reproduction · 复算

Four scripts cover [orbit arithmetic](checks/check_orbits.py), [local estimates](checks/check_pp.py), [varying errors](checks/check_refpp.py) and [rational cycles](checks/check_translated.py).

四个脚本核验轨道窗口、局部估计、变动误差和有理周期的有限算例。

Run from the repository root with Python 3.12 and assertions enabled. 在仓库根目录执行以下命令，保留 Python 断言。

```sh
sha256sum -c SHA256SUMS --quiet
python3 -B verify_paper.py
```

Use `python3 -B verify_paper.py --build` to check the PDF against the TeX sources with Tectonic and Poppler. 已缓存 TeX 依赖时可加 `--offline` 离线重编。

## Research status · 研究状态

The manuscript discloses generative AI assistance and awaits independent human peer review. Whether one positive integer can generate infinitely many consecutive A/B blocks remains open.

文稿已披露生成式 AI 的使用，尚未经独立人工同行评议。单个正整数能否连续走完无穷多个 A/B 块仍未解决。

[Project · 总仓库](https://github.com/zhouzhenxie/collatz-ab)　[Combined PDF · 合订本](https://github.com/zhouzhenxie/collatz-ab/blob/main/Collatz-AB-nine-papers.pdf)　[Versions · 版本与勘误](https://github.com/zhouzhenxie/collatz-ab/blob/main/docs/VERSIONS.md)
