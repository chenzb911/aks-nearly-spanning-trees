# 稀疏随机图同时包含所有近生成有界度树

[阅读论文（PDF）](paper/aks-nearly-spanning-trees.pdf) · [LaTeX 源码](paper/aks-nearly-spanning-trees.tex)

**Dongxiu Cai, Zhengbo Chen and Xiao-Dong Zhang**

School of Mathematical Sciences, MOE-LSC, SHL-MAC, Shanghai Jiao Tong University, 800 Dongchuan Road, Shanghai 200240, P.R. China

通讯作者为 Xiao-Dong Zhang（[xiaodong@sjtu.edu.cn](mailto:xiaodong@sjtu.edu.cn)）。

这份中文手稿给出 Alon、Krivelevich 和 Sudakov 关于随机图中近生成树普适性问题的候选证明。

## 主要结论

存在绝对常数 $C>0$，使得对任意固定的整数 $\Delta\ge 2$ 和固定的实数 $0<\varepsilon<1/2$，只要

$$
np\ge C\Delta\log(1/\varepsilon),
$$

当 $n\to\infty$ 时，以概率趋于一，同一张 $G(n,p)$ 同时包含所有顶点数至多 $\lfloor(1-\varepsilon)n\rfloor$、最大度至多 $\Delta$ 的树。每棵树可选用各自的嵌入。

## 编译

使用含有 CTeX 和 Fandol 字体的 TeX Live，在仓库根目录执行

```sh
cd paper
xelatex -halt-on-error aks-nearly-spanning-trees.tex
xelatex -halt-on-error aks-nearly-spanning-trees.tex
```

源码已包含参考文献，无需另行运行 BibTeX。
