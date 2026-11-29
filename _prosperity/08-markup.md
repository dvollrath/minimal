---
title: "Chapter 8: The race between market power and fixed costs"
chapter: 8
slug: 08-markup
---

The firm-level data is all from Compustat, accessed using [Wharton Research Data Service (2025)](#ref-compustat). As a baseline I use an extract copied from the original code of [De Loecker, Eeckhout, and Unger (2020)](#ref-dleudata2020), and I apply that extract to get updated data on the United States, and the same extract on Computstat Global to get information on firms from other countries. The data is predominantly from the U.S. given the size and scope of that economy. Counts of firm/year observations from different countries are: Australia (638), Belgium (114), Canada (38,701), Germany (675), Spain (287), France (852), Great Britain (3,045), Italy (272), Japan (1,549), South Korea (283), the Netherlands (1,187), Sweden (463), and the U.S. (308,623).

The ratios shown are from the reported amounts of cost of goods sold (COGS) relative to sales/turnover (SALE), or the selling, general, administrative costs (XSGA) relative to sales/turnover (SALE). Following [De Loecker, Eeckhout, and Unger (2020)](#ref-dleudata2020) I exclude any firm/year observation that reports negative SALE, COGS, or XSGA (presuming this is a reporting error or indicates a non-viable firm), and trim the top and bottom 5% of firms/year observations based on their SALE/COGS ratio. From that trimmed sample I also trim the top and bottom 1% of firm/year observations based on their XSGA/SALE ratio to get rid of outliers. The end result is a sample of 356,758 firm/year observations.

That data goes into the calculation of the markups by firm, which in principle is the price divided by the marginal cost. Both [Basu (2019)](#ref-basu2019) and [Syverson (2019)](#ref-syverson2019) provide reviews of the concepts involved in measuring firm-level (or industry-level or aggregate-level) markups. Because firms (or industries or economies) produce multiple products the concept of price is fuzzy to begin with, and the marginal cost is not something that is readily observed. Thus any calculation of a markup requires some set of assumptions how to assess prices and marginal costs. Basu and Syverson outline several approaches, but as in [De Loecker, Eeckhout, and Unger (2020)](#ref-dleu2020) I use a method based on their production function approach.

The firm-level markup is measured as usual using

$$
\mu_j = \frac{p_j}{m_j}
$$

where $$p_j$$ is the firm price and $$m_j$$ is the firm marginal cost. As noted the observation of both price and marginal cost is not possible given multiple products and the nature of cost accounting. Following [De Loecker, Eeckhout, and Unger (2020)](#ref-dleu2020) one can use a firm's cost minimization solution to get an estimate of the markup. Cost minimization is a constrained optimization problem that can be assessed using a Lagrangian approach,

$$
L_j = w v_j + f_j - \phi_j(q_j - \overline{q}),
$$

where $$w$$ is the cost of a unit of the variable input $$v_j$$, and $$w v_j$$ are total variable costs. $$f_j$$ are the fixed costs. $$\phi_j$$ is the multiplier determining the effect of the constraint, and that constraint involves the amount of actual output $$q_j$$ compared to some given requirement, $$\overline{q}$$. Standard techniques imply that the first-order condition with respect to variable inputs is evaluated when equal to zero

$$
\frac{\partial L_j}{\partial v_j} = w - \phi_j \frac{\partial q_j}{\partial v_j} = 0
$$

which can be re-arranged to

$$
\frac{\partial q_j}{\partial v_j}\frac{v_j}{q_j} = \frac{w v_j}{p_j q_j}\frac{p_j}{\phi_j}.
$$

On the left is the elasticity of output with respect to variable inputs. On the right is the ratio of variable costs to sales and the ratio of $$p_j/\phi_j$$. In the cost minimization problem the value of $$\phi_j$$ is the effect of changing the constraint on total costs, or in other words $$\phi_j = m_j$$ and therefore that the markup can be estimated by

$$
\hat{\mu}_j = \frac{p_j q_j}{w v_j}\frac{\partial q_j}{\partial v_j}\frac{v_j}{q_j}.
$$

The first ratio on the right is measurable from firm-level data using sales ($$p_j q_j$$) and the cost of goods sold ($$w v_j$$). The second ratio on the right is the elasticity of output with respect to $$v_j$$, and that elastiticity can be estimated in several ways. The “naive” estimate in the chapter is to set this elasticity to 0.85 for all firms in all countries in all years. An alternative production function approch uses an estimate from [De Loecker, Eeckhout, and Unger (2020)](#ref-dleu2020) unique to each industry (their “theta_WI1_ct”), and delivers a series similar to the naive one, with the most important point being that it is positively related to GDP per capita.

The question of the appropriate costs to include in the estimate of markups was raised in [Traina (2018)](#ref-traina2018), and [Hasenzagl and Pérez (2023)](#ref-HP23profitshare) make the same point when examining some extensions of the calculation of the markup. No one seems to question that cost of goods sold represents a variable cost (e.g. is part of $$w v_j$$). The question is whether selling, general, and administrative costs count as a variable cost, or are instead a fixed cost, or as seems most likely are a mix of both. The only way to resolve this would be to get detailed information from firms on exactly how they classify costs. Even if we had that I'm not sure it would change much about the conclusions in the book, as it the shift in costs themselves away from cost of goods sold that ultimately supports the idea that fixed costs are of increasing importance and thus made scale more important.

Measuring the markup at the aggregate level depends a bit on what one is looking to do. If you just want an indication of what the average markup is across firms, then looking at the raw average (as in Figure 8.2) is one option, or doing a weighted average of markups by sales would be useful, as in [De Loecker, Eeckhout, and Unger (2020)](#ref-dleu2020). Neither of these approaches is meant to do anything other than summarize firm-level outcomes in a manner easy to digest. In the chapter I calculate two weighted averages of markups. The sales weighted one is

$$
\overline{\mu}_{it} = \sum_{j \in J} \mu_{ijt} \frac{sale_{ijt}}{\sum_{j \in J} sale_{ijt}}
$$

where $$i$$ is the country, $$t$$ the year, and $$j$$ are the firms. The alternative weighted average is

$$
\overline{\mu}_{it} = \sum_{j \in J} \mu_{ijt} \frac{cogs_{ijt}}{\sum_{j \in J} cogs_{ijt}}
$$

where the weight is the share of cost of goods sold. Both approaches show that average markups went up, and are consistent with the data in and [De Loecker, Eeckhout, and Unger (2020)](#ref-dleu2020) and [De Loecker and Eeckhout (2018)](#ref-dle2018).

As others have pointed out, these simple approaches do not map into an “aggregate markup” for an economy, which has to be defined separately but which would have an algebraic relationship to the firm-level markups. As in [Edmond, Midrigan, and Xu (2023)](#ref-edmondetal2018) and other work, one concept of the aggregate markup is the ratio of GDP to factor costs, or in other words the inverse of factor's share of GDP (as opposed to economic profits). This will deliver a coherent relationship of an aggregate markup to individual markups, but as [Basu (2019)](#ref-basu2019) pointed out one has to be very careful here about mixing up individual markup concepts between gross output and value-added.

To see what I mean, define an aggregate markup, $$M$$, as

$$
M = \frac{\sum_{j \in J} PY_j}{\sum_{j \in J} COST_{Fj}} = \sum_{j \in J} \mu^V_j \frac{COST_{Fj}}{\sum_{j \in J} COST_{Fj}}
$$

where the first relationship is just the definition of $$M$$, and the second uses several additional definitions. First, note that the aggregate markup defined is a value-added markup of GDP over factor costs, and hence the breakdown in the second half depends on firm-level value-added markups, $$\mu^V_j$$. These are $$PY_j/COST_{Fj}$$, and using similar logic to above these should deliver a markup estimate assuming that $$COST_{Fj} = m_j Y_j$$, where that makes sense if one assumes value-added is constant returns to scale with respect to factors. Those firm-level value-added markups are properly weighted by the firm's share of all factor costs.

The concept of the aggregate markup $$M$$ is most useful as a measure of factor's share of value-added, which is a distributional question of great interest, and is related to the decline in labor's share of GDP. But $$M$$ itself is not very informative about market power or fixed costs or really about the markups at firms. It's best seen as an accounting tool for how GDP is split between factors and economic profits, and in that sense it would be better to look at $$1/M$$, or the factor share.

But $$\mu^V_j$$ is not the same thing as the $$\mu_j$$ I defined earlier as the markup, which depended on firm-level outcomes that track more closely to the idea of gross output. Being a little loose with notation that firm-level markup is

$$
\mu_j = \theta_j \frac{PQ_j}{COST_j} = \theta_j \frac{PY_j + COST_{Mj}}{COST_{Mj} + COST_{Fj}} \neq \mu^V_j \tag{A.26}
$$

where $$\theta_j$$ is the elasticity of sales with respect to variable costs. This is not measuring the same thing, obviously. If one does a cost-weighted average of the $$\mu_j$$ terms one gets

$$
\sum_{j \in J} \mu_j \frac{COST_{j}}{\sum_{j \in J} COST_{j}} = \frac{\sum_{j \in J} \theta_j PQ_j}{\sum_{j \in J} COST_{j}}.
$$

If we presume that $$\theta_j$$ elasticities are all the same, then this aggregate concept is something like gross output divided by factor and intermediate costs. This does not directly connect to the income breakdown of GDP so it isn't as obvious what we'd learn from this aggregate concept. The larger point is that a true “aggregate markup” is a construct built for a different purpose that the “weighted average markup” which is useful for looking at what happened to markups at the firm level.

The investigation of fixed costs is from [Klenow and Li (2025)](#ref-klenowli2025), and the extended information on firm size across countries I mentioned is from [Bento and Restuccia (2021)](#ref-bentorest2021).

## References

<ul class="prosperity-references">
  <li id="ref-basu2019">Basu, Susanto (2019). "Are Price-Cost Markups Rising in the United States? A Discussion of the Evidence." <em>Journal of Economic Perspectives</em> 33(3), pp. 3– 22. <a href="http://www.aeaweb.org/articles?id=10.1257/jep.33.3.3" target="_blank" rel="noopener noreferrer">http://www.aeaweb.org/articles?id=10.1257/jep.33.3.3</a></li>
  <li id="ref-bentorest2021">Bento, Pedro and Diego Restuccia (2021). "On average establishment size across sectors and countries." <em>Journal of Monetary Economics</em> 117(C), pp. 220– 242. <a href="https://ideas.repec.org/a/eee/moneco/v117y2021icp220-242.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/eee/moneco/v117y2021icp220-242.html</a></li>
  <li id="ref-dle2018">De Loecker and Jan Eeckhout (2018). "Global Market Power." <a href="https://ideas.repec.org/p/nbr/nberwo/24768.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/24768.html</a></li>
  <li id="ref-dleudata2020">De Loecker, Jan, Jan Eeckhout, and Gabriel Unger (2020). "Replication Data for: &#x27;The Rise of Market Power and the Macroeconomic Implications&#x27;." Retrieved from Harvard Dataverse. <a href="https://doi.org/10.7910/DVN/5GH8XO" target="_blank" rel="noopener noreferrer">https://doi.org/10.7910/DVN/5GH8XO</a>. <a href="https://doi.org/10.7910/DVN/5GH8XO" target="_blank" rel="noopener noreferrer">https://doi.org/10.7910/DVN/5GH8XO</a></li>
  <li id="ref-dleu2020">De Loecker, Jan Eeckhout, and Gabriel Unger (2020). "The Rise of Market Power and the Macroeconomic Implications [``Econometric Tools for Analyzing Market Outcomes&#x27;&#x27;]." <em>The Quarterly Journal of Economics</em> 135(2), pp. 561– 644. <a href="https://ideas.repec.org/a/oup/qjecon/v135y2020i2p561-644..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v135y2020i2p561-644..html</a></li>
  <li id="ref-edmondetal2018">Edmond, Chris, Virgiliu Midrigan, and Daniel Yi Xu (2023). "How Costly Are Markups?." <em>Journal of Political Economy</em> 131(7), pp. 1619– 1675. <a href="https://doi.org/10.1086/722986" target="_blank" rel="noopener noreferrer">https://doi.org/10.1086/722986</a></li>
  <li id="ref-HP23profitshare">Hasenzagl, Thomas and Luis Pérez (2023). "The Micro-Aggregated Profit Share."</li>
  <li id="ref-klenowli2025">Klenow, Peter J. and Huiyu Li (2025). "Entry Costs Rise with Growth." <em>Journal of Political Economy Macroeconomics</em> 3(1), pp. 43– 74. <a href="https://ideas.repec.org/a/ucp/jpemac/doi10.1086-733979.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ucp/jpemac/doi10.1086-733979.html</a></li>
  <li id="ref-syverson2019">Syverson, Chad (2019). "Macroeconomics and Market Power: Context, Implications, and Open Questions." <em>Journal of Economic Perspectives</em> 33(3), pp. 23– 43. <a href="https://ideas.repec.org/a/aea/jecper/v33y2019i3p23-43.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/jecper/v33y2019i3p23-43.html</a></li>
  <li id="ref-traina2018">Traina, James (2018). "Is Aggregate Market Power Increasing? Production Trends Using Financial Statements." <a href="https://ideas.repec.org/p/zbw/cbscwp/272.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/zbw/cbscwp/272.html</a></li>
  <li id="ref-compustat">Wharton Research Data Service (2025). "Compustat Fundamentals Annual." <a href="https://wrds-web.wharton.upenn.edu/wrds/" target="_blank" rel="noopener noreferrer">https://wrds-web.wharton.upenn.edu/wrds/</a></li>
</ul>
