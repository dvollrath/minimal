---
title: "Chapter 16: Can workers take more growth?"
chapter: 16
slug: 16-distribution
---

Labor force participation rates are from the [Organization for Economic Co-operation and Development (2025)](#ref-oecd) from their Employment section, which has an explicit dataset of labor force participation rates by age groups. I use the annual rates for all individuals (regardless of gender), and use the seasonally adjusted rates (which is technically irrelevant as I'm using the annual data). The age groups and data are reported after removing country fixed effects.

The employment and value-added shares are also from the [Organization for Economic Co-operation and Development (2025)](#ref-oecd), from the Structural Analysis Database (STAN). Data from 1995 and after is included as that captures a larger set of countries in each year. The real estate industry is excluded from the relationship.

Data on the labor share is also from STAN. In this case I sum the reported labor compensation data across industries for each country/year, and sum the reported value added across industries for each country/year, and then divide the former by the latter to find labor compensation as a fraction of value-added. The data on labor share in the figure remove country-level fixed effects.

[Karabarbounis (2024)](#ref-kara2024) documents the decline in the labor share for the United States in detail, and then compares to patterns from other countries using the [Feenstra, Inklaar, and Timmer (2015)](#ref-pwt). As noted in the text the labor share I report does not match his in levels or in trends. The major difference arise because of the treatment of proprietors income. In principle GDP can be broken down on an income basis as follows

$$
\begin{align*}
\text{GDP} &= \text{Compensation } + \text{Proprietor's Income } + \text{Rental income} \\
	           &+ \text{Corporate Profits } + \text{Interest } + \text{Taxes on production } \\
	           &+ \text{Miscellaneous adjustments} + \text{Depreciation }
\end{align*}
$$

The labor share that Karabarbounis calculates is

$$
\text{Share} = \frac{\text{Compensation } + \phi \times \text{Proprietor's Income }}{\text{GDP} - \text{Taxes on production } - \text{Miscellaneous adjustments}}
$$

where the term $$\phi$$ is the proportion of proprietor's income assumed to be labor income, and several variants of this are presented in his paper. The adjustments in the denominator are equivalent to assuming that labor and capital share the costs/benefits of taxes and miscellaneous adjustments equally. Those are both relatively small and do not influence the measures by much at all.

The primary difference between his preferred measures and what I showed in the chapter is that I implicitly set $$\phi = 0$$, ignoring some portion of labor income. There is no correct way to allocate proprietor's income, although it seems obvious that in reality $$\phi$$ should be greater than zero. As mentioned in the text, one can see the shares I report as the share of “regular wages and salaries, with benefits” as part of GDP, which is not quite the same as the whole labor share.

There are open questions about whether the decline in the labor share represents a real phenomenon or is an artefact of changes in national accounting principles. [Koh, Santaeulàlia-Llopis, and Zheng (2020)](#ref-ksz2020) attribute the entire decline in the labor share of the United States to the change to treating intellectual property as a capital good rather than an expense. This shifted expenditures on IP from being an intermediate good (for the most part) into being part of the the value-added of firms, similar to how purchases of tangible capital stocks are not considered intermediate good purchases. To balance output and income the additional value-added from IP was attributed to gross operating surplus, meaning it was assumed to be part of corporate profits, rental income, interest, or depreciation. This mechanically lowered the labor share.

The firm-level inequality results are from [Song et al. (2019)](#ref-spgbvw2019). Similar studies with similar results include [Card, Heining, and Kline (2013)](#ref-chk2013) for West Germany, [Håkanson, Lindqvist, and Vlachos (2021)](#ref-hlv2021) for Sweden, and [Faggio, Salvanes, and Reenen (2010)](#ref-fsv2010) for the United Kingdom.

[Eckert, Ganapati, and Walsh (2022)](#ref-fgw2022) document that “business services”, which I referred to as professional services, as the core driver of the increased wage premium to dense places (e.g. cities) in the United States. The link this to the drop in IT prices and the complementarity of IT capital and scale. Cheap IT made it possible to build big services firms that required high wage labor to staff, in short.

## Inequality and scale

The logic behind the effect of income distribution on potential scale goes back to [Chapter 7](/prosperity/07-scale/#sec-scale) and the relationship of scale and fixed costs. Return to that basic condition:

$$
(\mu_j -1) m_j Q_j \geq F_j
$$

where $$\mu_j$$ is the markup, $$m_j$$ the marginal cost, $$F_j$$ the fixed cost, and $$Q_j$$ the quantity of units the firm can sell. If this condition holds, it pays for them to enter. Think of that quantity as determined by the amount an individual might purchase, $$q_j$$, and let $$R$$ be the number of people rich enough to afford this product at all, for whatever reason, and $$R \leq N$$ means that the number of rich people is less than the total population, or there is inequality. Then the condition is

$$
(\mu_j - 1) m_j q_j R \geq F_j
$$

and entry only occurs if $$R$$ is big enough, $$q_j$$ is big enough, or $$\mu_j$$ is big enough, taking the marginal cost $$m_j$$ as a given.

The balance we need to find is that $$R$$ and $$\mu_j$$ are related. In other words, to get entry we need the product $$(\mu_j - 1)R$$ to be big enough. If we redistribute income, then this will raise $$R$$, but can lower the average income of the people in that group (i.e. we are moving money from relatively rich to relatively poor), which because of the Second Law will lower $$\mu_j$$. Without a clear quantitative estimate of the relationship of $$\mu_j$$ and income, and a clear quantitative estimate of how redistribution will affect incomes and the number $$R$$, there isn't any firm conclusion that one can draw. It's plausible that redistribution to raise $$R$$ will make entry more viable so long as the fall in $$\mu_j$$ is small.

[Murphy, Shleifer, and Vishny (1989)](#ref-msv1989) use something like this mechanism and discuss how it determines how, or if, an economy will grow. Their concept revolved around how industrialization - the introduction of new high-fixed cost products - depended on the size of the domestic market. This required the income in the economy to be distributed widely enough that there were sufficient customers to purchase the products. This depended on customers having a love of variety.

[Matsuyama (2002)](#ref-matsuyama2002) extended this to a dynamic setting, and generated what he called the “flying geese” pattern of development, where one after the other different products and industries are introduced. This required a hierarchical set of preferences in which people expand the varieties they like to consume as they get richer (e.g. they want to buy food, then if they have enough food they'll spend money on clothes, and if they have enough money after buying food and clothes they'll buy a phone, etc..). With fixed costs associated with each product, it is the case that as they get more affordable, the market for the product grows as more people lower down the income gradient can afford it. Hence over time as products get more affordable they become mass consumption products, but start out as niche products. What's interesting with Matsuyama's analysis is that too much inequality, development just stops. There is never enough demand by the poorest to justify the fixed costs of the next expansion of a product to mass availability. But there is also a problem with too much equality. Without some rich consumers, there is never enough demand to cover the fixed costs of introducing the niche luxury precursor.

Finally, [Foellmi and Zweimuller (2006)](#ref-fz2006) looked at a model of innovation that depended on $$\mu_j$$ and $$R$$, although they used alternative terminology, and provided an explicit way of connecting the distribution and the markup. As with the other papers, they have a trade-off between the “price effect” (the markup) and the “market size effect” (the number of people who can afford a product). Similar to the other papers, for any given initial level of income there is some threshold of inequality that is necessary for innovation. You can think of this as saying that there are situations where even maximizing $$R$$ so that $$R \rightarrow N$$, they may not support a high enough markup to ensure entry. Lowering $$R$$ and raising $$\mu_j$$ thus becomes necessary to get innovation started.

## References

<ul class="prosperity-references">
  <li id="ref-chk2013">Card, David, Jörg Heining, and Patrick Kline (2013). "Workplace Heterogeneity and the Rise of West German Wage Inequality." <em>The Quarterly Journal of Economics</em> 128(3), pp. 967– 1015. <a href="https://ideas.repec.org/a/oup/qjecon/v128y2013i3p967-1015.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v128y2013i3p967-1015.html</a></li>
  <li id="ref-fgw2022">Eckert, Fabian, Sharat Ganapati, and Conor Walsh (2022). "Urban-Biased Growth: A Macroeconomic Analysis." <a href="https://ideas.repec.org/p/nbr/nberwo/30515.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/30515.html</a></li>
  <li id="ref-fsv2010">Faggio, Giulia, Kjell G. Salvanes, and John Van Reenen (2010). "The evolution of inequality in productivity and wages: panel data evidence." <em>Industrial and Corporate Change</em> 19(6), pp. 1919– 1951. <a href="https://ideas.repec.org/a/oup/indcch/v19y2010i6p1919-1951.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/indcch/v19y2010i6p1919-1951.html</a></li>
  <li id="ref-pwt">Feenstra, Robert C., Robert Inklaar, and Marcel P. Timmer (2015). "The Next Generation of the Penn World Table." <em>American Economic Review</em> 105(10), pp. 3150– 82. <a href="https://www.aeaweb.org/articles?id=10.1257/aer.20130954" target="_blank" rel="noopener noreferrer">https://www.aeaweb.org/articles?id=10.1257/aer.20130954</a></li>
  <li id="ref-fz2006">Foellmi, Reto and Josef Zweimuller (2006). "Income Distribution and Demand-Induced Innovations." <em>The Review of Economic Studies</em> 73(4), pp. 941– 960. <a href="https://ideas.repec.org/a/oup/restud/v73y2006i4p941-960.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/restud/v73y2006i4p941-960.html</a></li>
  <li id="ref-hlv2021">Håkanson, Christina, Erik Lindqvist, and Jonas Vlachos (2021). "Firms and Skills: The Evolution of Worker Sorting." <em>Journal of Human Resources</em> 56(2), pp. 512– 538. <a href="https://ideas.repec.org/a/uwp/jhriss/v56y2021i2p512-538.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/uwp/jhriss/v56y2021i2p512-538.html</a></li>
  <li id="ref-kara2024">Karabarbounis, Loukas (2024). "Perspectives on the Labor Share." <em>Journal of Economic Perspectives</em> 38(2), pp. 107– 136. <a href="https://ideas.repec.org/a/aea/jecper/v38y2024i2p107-36.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/jecper/v38y2024i2p107-36.html</a></li>
  <li id="ref-ksz2020">Koh, Dongya, Santaeulàlia-Llopis, and Yu Zheng (2020). "Labor Share Decline and Intellectual Property Products Capital." <em>Econometrica</em> 88(6), pp. 2609– 2628. <a href="https://ideas.repec.org/a/wly/emetrp/v88y2020i6p2609-2628.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/wly/emetrp/v88y2020i6p2609-2628.html</a></li>
  <li id="ref-matsuyama2002">Matsuyama, Kiminori (2002). "The Rise of Mass Consumption Societies." <em>Journal of Political Economy</em> 110(5), pp. 1035– 1070. <a href="https://ideas.repec.org/a/ucp/jpolec/v110y2002i5p1035-1070.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ucp/jpolec/v110y2002i5p1035-1070.html</a></li>
  <li id="ref-msv1989">Murphy, Kevin M., Andrei Shleifer, and Robert Vishny (1989). "Income Distribution, Market Size, and Industrialization." <em>The Quarterly Journal of Economics</em> 104(3), pp. 537– 564. <a href="https://ideas.repec.org/a/oup/qjecon/v104y1989i3p537-564..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v104y1989i3p537-564..html</a></li>
  <li id="ref-oecd">Organization for Economic Co-operation and Development (2025). "OECD Data Explorer." <a href="https://data-explorer.oecd.org/" target="_blank" rel="noopener noreferrer">https://data-explorer.oecd.org/</a></li>
  <li id="ref-spgbvw2019">Song, Jae, David J Price, Fatih Guvenen, Nicholas Bloom, and Till Wachter (2019). "Firming Up Inequality." <em>The Quarterly Journal of Economics</em> 134(1), pp. 1– 50. <a href="https://ideas.repec.org/a/oup/qjecon/v134y2019i1p1-50..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v134y2019i1p1-50..html</a></li>
</ul>
