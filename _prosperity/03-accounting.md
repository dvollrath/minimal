---
title: "Chapter 3: Accounting for slow growth"
chapter: 3
slug: 03-accounting
---

Accounting for growth in the standard way starts with this expression

$$
g_Y = \alpha g_K + (1-\alpha) g_H + (1-\alpha) g_A
$$

where $$g_X$$ refers to the growth rate of variable $$X$$. $$Y$$ here is real GDP, $$K$$ is the aggregate physical capital stock, $$H$$ is a measure of total human capital, and $$A$$ is total factor productivity (TFP). $$\alpha$$ and $$1-\alpha$$ are the elasticities of GDP with respect to physical capital and human capital, respectively. The fact that they add up to one implies that this accounting presumes that GDP is constant returns to scale with respect to the two capital stocks (e.g. if they both double, GDP will double). Multiplying $$g_A$$ by $$(1-\alpha)$$ is simply a scaling decision as $$A$$ has no natural units. It doesn't have any particular implication about how TFP affects the economy. One can imagine there is an aggregate production function that this is derived from, but that isn't necessary.

The growth rate of GDP per capita is

$$
g_y = g_Y - g_L
$$

where $$g_L$$ is the growth rate of population. Plugging this in, and then re-arranging terms yields

$$
g_y = \frac{\alpha}{1-\alpha} (g_K - g_Y) + (g_H - g_L) + g_A.
$$

The first term in parentheses involves the growth rate of GDP, and it captures the growth rate of the capital/output ratio, $$K/Y$$. The reason to look at growth this way is because the production of capital is part of GDP (i.e. the “I” in the standard national income accounting), and so there is a feedback effect. If capital goes up, so does GDP. But if GDP goes up, so does capital. Hence the contribution of capital is the growth rate of capital *net* of the growth rate of GDP. Capital accumulation adds to growth in GDP per capita only if it runs faster than GDP growth.

The human capital per capita term in the second parentheses gets broken down as follows:

$$
g_H - g_L = g_{Ed} + g_{Hours} + g_{LFP}
$$

where $$g_{Ed}$$ is the growth of human capital due to education, $$g_{Hours}$$ due to increased or decreased hours of work, and $$g_{LFP}$$ accounts for growth or decline in the labor force participation rate.

There is no way to measure $$g_A$$ other than as a residual, so once we have data on all the other terms we can calculate

$$
g_A = g_y - \frac{\alpha}{1-\alpha} (g_K - g_Y) - (g_H - g_L).
$$

[Solow (1957)](#ref-solow57) is the original breakdown of growth across factors and productivity, and because of this the term $$g_A$$ is often referred to as “Solow's Residual”. What I've outlined here is a modification of his original work, but those modifications are slight changes to measurement and not a fundamental change in approach.

I implement this accounting using data from the Penn World Tables ([Feenstra, Inklaar, and Timmer, 2015](#ref-pwt)). $$Y$$ is the “rgdpe” concept, which measures real GDP from the expenditure perspective, adjusted for purchasing power parities to be comparable across countries. $$K$$ is measured using the “rnna” concept which is real physical capital measured at constant national prices. $$Ed$$ is measured using the PWT calculation of the human capital due to education, which itself is a calculation based on years of education valued using a Mincerian approach, and I leave the details to the PWT. $$Hours$$ are the average annual hours of work. The value of $$\alpha$$ used is 0.3 and the same for every country. That's almost certainly wrong in any given country/year, but varying this within a plausible range does not change the overall findings. In one of my own papers ([Vollrath, 2024](#ref-dv2024)) I calculate this value for the U.S. using more detailed data and methods from [Baqaee and Farhi (2020)](#ref-bf2020), and while 0.3 is towards the higher end, it is a value well within the plausible range for this elasticity.

$$LFP$$ is from the OECD ([Organization for Economic Co-operation and Development, 2025](#ref-oecd)), calculated as

$$
LFP = \frac{N_{all} - N_{GE65} - N_{LT20}}{N_{all}}
$$

where $$N_{all}$$ is total population, $$N_{GE65}$$ is population greater than or equal to 65, and $$N_{LT20}$$ is population less than 20 years old.

For each growth rate I calculate a 10-year average, so that for any variable $$X$$ the forward looking growth rate $$g_X$$ as of time $$t$$ is

$$
g_{Xt} = \frac{\ln X_{t+10} - \ln X_t}{10}.
$$

In Figure 3.1 the countries included are limited to those that have achieved a relative GDP per capita of 2.3 or higher at any point, as defined in [Appendix 2](/prosperity/02-rich/), and which also have sufficient data from the OECD to warrant inclusion in later chapters. The countries are not, then, in any way a random sample or universal sample of rich countries, but were selected for data availability and relevance. Countries excluded include those that are financial centers (e.g. Luxembourg and Ireland) or heavy oil producers (e.g. Saudi Arabia, Qatar) despite both being objectively rich. The final list of 14 countries included is: Australia, Belgium, Canada, Denmark, France, Germany, Great Britain, Italy, Japan, the Netherlands, South Korea, Spain, Sweden, and the United States.

[Baumol (1986)](#ref-baumol1986) plotted the same kind of data as in Figure 3.1 with an older version of the Penn World Tables and fewer countries, but the concept was identical. [De Long (1988)](#ref-delong1988) pointed out that this didn't prove anything about the long-run convergence of *any* country as Baumol's sample only included those countries that had, by definition, already converged. There followed almost two decades of debate about how, when, and if convergence of countries would occur. I'll point to [Johnson and Papageorgiou (2020)](#ref-jp2020) for a summary of that history and where the debate stands. As noted in the text, that debate is beside the point in this book.

The claim that capital is unable to drive growth in GDP *per capita* in the long run is the crucial point of [Solow (1956)](#ref-solow1956), and one can make a good argument that all of growth economics is a response to that finding and that paper. That's a different than saying that capital doesn't matter for growth even in the short or medium run, which might occur in the case of transitory growth, where growth is high as countries catch up to a balanced growth path. But the data in Figure 3.2 suggests that capital isn't even that important for transitory growth.

Capital accumulation does matter for the level of GDP per capita, so that a place which spends a bigger share of GDP building capital will have a higher GDP in the long run, it just will not grow faster in the long run. The best analogy here is the one with height, as mentioned in the chapter. Genetics dictate the level of height, but don't change the growth rate of adults. It turns out that the variation in the capital accumulation “genetics” of rich countries don't vary that much either, a point made by [Klenow and Rodriguez-Clare (1997)](#ref-krc1997) and [Hall and Jones (1999)](#ref-halljones1999), and confirmed by [Caselli (2005)](#ref-caselli2005) in a variety of settings. Nothing to date has overturned the relative importance of productivity over capital for growth rates and differences in levels of GDP.

## Approaches to accounting

The difference in doing productivity or affordability accounting can be shown via how GDP is broken down. Let Nominal GDP, $$PY$$, be the sum of nominal spending on $$J$$ different products. These “products” could be consumption categories, firms, industries or specific products. The $$P$$ in nominal GDP refers to a price index while $$Y$$ refers to the measure of real GDP, and it is growth of $$Y$$ that we are trying to account for.

<a id="eq-py"></a>

$$
PY = \sum_{j \in J} p_j c_j . \tag{A.1}
$$

Take logs and totally differentiate this for

<a id="eq-dlnpy"></a>

$$
d \ln PY = \sum_{j \in J} s_j d \ln p_j + \sum_{j \in J} s_j d \ln c_j, \tag{A.2}
$$

where

<a id="eq-sj"></a>

$$
s_j = \frac{p_j c_j}{PY} \tag{A.3}
$$

are expenditure shares. The expression ([A.2](/prosperity/03-accounting/#eq-dlnpy)) says that nominal GDP grows either because the prices grow (the first term) or because quantities grow (the second). The effect of any given change depends on how big the expenditure share is on that product.

Re-arranging ([A.2](/prosperity/03-accounting/#eq-dlnpy)) we have

$$
\sum_{j \in J} s_j d \ln c_j = d \ln PY - \sum_{j \in J} s_j d \ln p_j,
$$

which because $$\sum_{j \in J} s_j = 1$$ by the definition of ([A.1](/prosperity/03-accounting/#eq-py)), we can write this as

$$
\sum_{j \in J} s_j d \ln c_j = \sum_{j \in J} s_j (d \ln PY - d \ln p_j),
$$

which written in terms of growth rates is

<a id="eq-two-approaches"></a>

$$
\sum_{j \in J} s_j g_{cj} = \sum_{j \in J} s_j (g_{PY} - g_{pj}), \tag{A.4}
$$

where $$g_{cj}$$ is the growth rate of consumption of good $$j$$, $$g_{pj}$$ the growth rate of price, and $$g_{PY}$$ the growth rate of nominal expenditure. I've used the approximation that $$g_{x} \approx d \ln x$$.

Either side of this measures the growth rate of real GDP. The left-hand side is the expenditure share weighted sum of real consumption growth, holding the price constant. The right-hand side is the growth rate of nominal GDP deflated by the growth rate of the price index, where that price index is the expenditure share weighted sum of price growth. In practice all national statistical agencies use the right-hand side, as data on nominal spending and prices tends to be easy to observe, while actual quantities consumed are not.

The production approach leverages the left-hand side of ([A.4](/prosperity/03-accounting/#eq-two-approaches)) so that

$$
g_Y = \sum_{j \in J} s_j g_{cj}
$$

and assumes that each $$d \ln c_j$$ can be defined by

$$
g_{cj} = \alpha_j g_{Kj} + (1-\alpha_j) g_{Hj} + g_{Aj}
$$

where $$K_j$$ is the capital used to product $$c_j$$, $$H_j$$ is the human capital, and $$A_j$$ is the level of total factor productivity. Plugging that in we have that

$$
g_Y = \sum_{j \in J} s_j (\alpha_j g_{Kj} + (1-\alpha_j) g_{Hj} + g_{Aj}).
$$

The production approach then adds and subtracts $$\alpha g_K$$ and $$(1-\alpha) g_H$$ from the right-hand side, where $$K = \sum_{j \in J} K_j$$ and $$L = \sum_{j \in J} H_j$$. The value of $$\alpha$$ (and $$1-\alpha$$) is in principle an appropriately weighted sum of the various $$\alpha_j$$ values. Regardless, we can write

<a id="eq-production-approach"></a>

$$
g_Y = \alpha g_K + (1-\alpha) g_H + g_A \tag{A.5}
$$

where

$$
g_A = \sum_{j \in J} s_j g_{Aj} + \sum_{j \in J} s_j (\alpha_j g_{Kj} - \alpha g_K) + \sum_{j \in J} s_j ((1-\alpha_j) g_{Hj} -  (1-\alpha) g_H).
$$

GDP growth in ([A.5](/prosperity/03-accounting/#eq-production-approach)) is either growth in aggregate capital, growth in aggregate human capital, or growth in total factor productivity, $$g_A$$. It can be re-arranged as above into the form depending on $$g_K - g_Y$$, but we don't need to work through that to see the implication.

Total factor productivity (TFP) growth is not a simple object. It includes an expenditure share weighted sum of product-level productivity growth rates, which means that expenditure shares matter for TFP growth no matter what. But in addition, differentials in the growth rate of capital or labor growth between a product and it's aggregate equivalent matter, again weighted by expenditure shares. Thus TFP growth is hard to interpret, barring some very severe assumptions about the values of $$\alpha_j$$ or the growth rates of capital and labor. This might not be a huge problem if $$g_A$$ was a small contributor to growth, but as the data show it is the only explanation for growth. Most of the interesting information about growth is thus mixed together in the $$g_A$$ term with no easy way to parse out the individual components.

The affordability approach uses the right-hand side of ([A.4](/prosperity/03-accounting/#eq-two-approaches)) to explain growth,

<a id="eq-gy-affordability"></a>

$$
g_Y = \sum_{j \in J} s_j (g_{PY} - g_{pj}). \tag{A.6}
$$

The individual terms inside the summation are the affordability growth of a product $$j$$, nominal spending growth minus the growth of the price of product $$j$$,

<a id="eq-affordability-growth"></a>

$$
g_{Afford,j} = g_{PY} - g_{pj}. \tag{A.7}
$$

From this we can look explicitly at the role that affordability growth and expenditure shares play. Expenditure shares are not influencing several different terms, and affordability growth is straightforward to measure.

It isn't that the affordability approach is right and the production approach wrong. The affordability approach offers no explanation of why $$g_{Afford,j}$$ is either big or small for a given product. But for looking at growth from the perspective of demand and Marshall's Second Law, it is more informative.

Of note, the growth in the price index $$P$$ that is part of nominal income is

$$
g_P = \sum_{j \in J} s_j g_{pj}
$$

and that

$$
g_Y = g_{PY} - g_P,
$$

which is in line with how national statistical agencies calculate real GDP growth in practice. All the affordability approach does is incorporate the $$g_{PY}$$ term into the $$g_P$$ term to think about how the price of each product compares to nominal GDP growth, rather than separating out the calculation of the price index.

For Figure 3.3 the data used are from the Penn World Tables ([Feenstra, Inklaar, and Timmer, 2015](#ref-pwt)). The measure of nominal GDP per capita growth is growth in “GDP at current national prices” minus the growth in population. The growth rate of the price index is inferred from the above equation $$g_P = g_{PY} - g_{Y}$$, where growth in nominal income is growth in the same “GDP at current national prices” and growth in real GDP is growth in the “rgdpna” concept, real GDP at constant national prices.

## References

<ul class="prosperity-references">
  <li id="ref-bf2020">Baqaee, David Rezza and Emmanuel Farhi (2020). "Productivity and Misallocation in General Equilibrium." <em>The Quarterly Journal of Economics</em> 135(1), pp. 105– 163. <a href="https://ideas.repec.org/a/oup/qjecon/v135y2020i1p105-163..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v135y2020i1p105-163..html</a></li>
  <li id="ref-baumol1986">Baumol, William J (1986). "Productivity Growth, Convergence, and Welfare: What the Long-run Data Show." <em>American Economic Review</em> 76(5), pp. 1072– 1085. <a href="https://ideas.repec.org/a/aea/aecrev/v76y1986i5p1072-85.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v76y1986i5p1072-85.html</a></li>
  <li id="ref-caselli2005">Caselli, Francesco (2005). "Accounting for Cross-Country Income Differences." In Aghion, Philippe and Steven Durlauf (eds.), <em>Handbook of Economic Growth</em>. North-Holland.</li>
  <li id="ref-delong1988">De Long, J Bradford (1988). "Productivity Growth, Convergence, and Welfare: Comment." <em>American Economic Review</em> 78(5), pp. 1138– 1154. <a href="https://ideas.repec.org/a/aea/aecrev/v78y1988i5p1138-54.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v78y1988i5p1138-54.html</a></li>
  <li id="ref-pwt">Feenstra, Robert C., Robert Inklaar, and Marcel P. Timmer (2015). "The Next Generation of the Penn World Table." <em>American Economic Review</em> 105(10), pp. 3150– 82. <a href="https://www.aeaweb.org/articles?id=10.1257/aer.20130954" target="_blank" rel="noopener noreferrer">https://www.aeaweb.org/articles?id=10.1257/aer.20130954</a></li>
  <li id="ref-halljones1999">Hall, Robert and Charles I. Jones (1999). "Why Do Some Countries Produce So Much More Output per Worker than Others?." <em>Quarterly Journal of Economics</em> 114(1), pp. 83– 116.</li>
  <li id="ref-jp2020">Johnson, Paul and Chris Papageorgiou (2020). "What Remains of Cross-Country Convergence?." <em>Journal of Economic Literature</em> 58(1), pp. 129– 175. <a href="https://ideas.repec.org/a/aea/jeclit/v58y2020i1p129-75.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/jeclit/v58y2020i1p129-75.html</a></li>
  <li id="ref-krc1997">Klenow, Peter J. and Andres Rodriguez-Clare (1997). "The Neo-Classical Revival in Growth Economic: Has it Gone Too Far?." <em>NBER Macroeconomics Annual</em> 12.</li>
  <li id="ref-oecd">Organization for Economic Co-operation and Development (2025). "OECD Data Explorer." <a href="https://data-explorer.oecd.org/" target="_blank" rel="noopener noreferrer">https://data-explorer.oecd.org/</a></li>
  <li id="ref-solow1956">Solow, Robert M. (1956). "A Contribution to the Theory of Economic Growth." <em>The Quarterly Journal of Economics</em> 70(1), pp. pp. 65– 94. <a href="http://www.jstor.org/stable/1884513" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1884513</a></li>
  <li id="ref-solow57">Solow, Robert M. (1957). "Technical Change and the Aggregate Production Function." <em>The Review of Economics and Statistics</em> 39(3), pp. 312– 320. <a href="http://www.jstor.org/stable/1926047" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1926047</a></li>
  <li id="ref-dv2024">Vollrath, Dietrich (2024). "The Elasticity of Aggregate Output with Respect to Capital and Labor." <em>American Economic Journal: Macroeconomics</em> 16(4), pp. 470– 504. <a href="https://ideas.repec.org/a/aea/aejmac/v16y2024i4p470-504.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aejmac/v16y2024i4p470-504.html</a></li>
</ul>
