---
title: "Chapter 6: The decline in affordability across industries"
chapter: 6
slug: 06-production
---

The OECD data on output by industry is from their annual GDP and components, output approach series ([Organization for Economic Co-operation and Development, 2025](#ref-oecd)). The shares of GDP are calculated as nominal output of an industry divided by nominal GDP. I use the separate series for nominal GDP in that ratio, rather than adding up the industry-level nominal outputs, as in some countries and years a single industry might be missing. Affordability growth for an industry is calculated as in ([A.7](/prosperity/03-accounting/#eq-affordability-growth)) where $$g_{PY}$$ is the growth rate of nominal GDP per capita, and $$g_{pj}$$ is the growth rate of the value-added price index reported by the OECD. For a handful of industries in specific countries (e.g. real estate in the United States) the value-added price index is provided, and I use the gross output price index instead.

Figure 6.1 plotted the relationship of value-added share changes to affordability growth, based on annual changes. Using longer windows of time does not change the fundamental relationship. The estimated relationship of regressing the change in log value-added share on change in log affordability is -0.475 (0.053) using the annual data, where the parentheses indicate the size of the standard error clustered on country/industry. Using five-year lags the point estimate is -0.510 (0.049), and using then-year lags the estimate is -0.321 (0.061). The code provided in support of the book includes a script to estimate these relationships and allows the reader to investigate the strength of this relationship.

In Chapter 5 I calculated a statistic measuring the rough price sensitivity of expenditure shares to affordability. I can do the same kind of estimate using value-added shares and affordability for industries, and the techniques are in the chapter notes from the  prior chapter. [Figure A.2](/prosperity/06-production/#fig-est-industry-sensitive) plots this statistic against GDP per capita, and we get the same kind of negative relationship as with consumer products. In fact, this indicates that the decline in sensitivity to industry prices was even more stark than with consumer products.

<figure class="prosperity-figure" id="fig-est-industry-sensitive">
  <img src="/assets/images/prosperity/Rich-App6-Fig1.png" alt="Sensitivity to industry prices was lower in richer countries">
  <figcaption><strong>Figure A.2: Sensitivity to industry prices was lower in richer countries</strong></figcaption>
  <p class="figure-notes">Note: Data is from <a href="#ref-oecd">Organization for Economic Co-operation and Development (2025)</a> and author's calculations. Binned data for country/year observations. Country effects are removed.</p>
</figure>

The simple statistic is consistent with results from more sophisticated studies. Diego Comin, Daniel Lashkari, and Marti Mestieri estimated preferences across three broad industries (agriculture, manufacturing, and services) and also found that rich countries were less willing to substitute across products, consistent with my data. Using the same set of three industries, Simon Alder, Timo Boppart, and Andreas Müller estimated elasticities of substitution for each pair of industries, and found that those declined over time as countries grew rich. These aren't the exact same industries I used or the same method, but they are all consistent with the estimates in [Figure A.2](/prosperity/06-production/#fig-est-industry-sensitive).

## Calculating the drag from expenditure changes

This chapter cited a number of 35 basis points for the additional drag produced by the changes in value-added shares associated with affordability growth. The calculations behind that number are as follows. The effect of value-added shares on growth can be seen by starting with the expression for ([A.6](/prosperity/03-accounting/#eq-gy-affordability)), and which I've replicated here.

$$
g_Y = \sum_{j \in J} s_j (g_{PY} - g_{pj}).
$$

Add and subtract terms like this

<a id="eq-gc-mean-covar"></a>

$$
g_Y =  \sum_{j \in J} \frac{1}{J} (g_{PY} - g_{pj}) + \sum_{j \in J} (s_j - 1/J) (g_{PY} - g_{pj}), \tag{A.23}
$$

where $$J$$ is the raw number of industries that make up total spending. The first term on the right is the raw average of affordability growth of industries. The best way to think about this term is that it's what growth would be if there was no correlation between value-added shares and affordability growth at all.

The second summation term is the existing drag on growth that arises because $$s_j$$ are correlated to affordability growth rates. For country $$i$$ in year $$t$$ the drag is

<a id="eq-growth-drag"></a>

$$
\text{Drag}_{it} = \sum_{j \in J} (s_{ijt} - 1/J) (g_{PYit} - g_{pijt}) \tag{A.24}
$$

where the additional subscripts refer to the country/year specific observation of each item described above. Note that the drag need not be negative. This depends whether the current size of an industry (in terms of $$s_{ijt}$$ relative to $$1/J$$) is positively or negatively related to the affordability growth rate.

What I calculate in the chapter is the change in this drag term between 2025 and 2050, not the absolute size of the drag in either year. To make the forecast I utilize the prior equation and ask how much the drag term (the second summation) will change given a predicted change in the $$s_j$$ terms, but holding the affordability growth rates constant. The additional drag in country $$i$$ is

$$
\text{Forecast}_i = \text{Drag}_{i,2050} - \text{Drag}_{i,2025} = \sum_{j \in J} (s_{ij,2050} - s_{ij,2025}) (g_{PYi} - g_{pij}).
$$

Affordability growth for industry $$j$$ in country $$i$$, $$g_{PYi} - g_{pij}$$, is calculated as the average affordability growth of that industry in that country in the years 2001-2019. I use recent years because we know affordability growth rates declined as countries got rich, but I exclude data from 2020-2023 because the pandemic era is presumed to have affected growth rates in a way that doesn't reflect long-run trends.

The share $$s_{ij,2025}$$ for an industry is calculated from the OECD data on nominal GDP and nominal value-added. The future share is extrapolated from the negative relationship of affordablity growth and growth in expenditure shares shown in the chapter. To be specific, using the entire set of existing data with all countries, industries, and years I estimate the following regression

$$
g_{sijt} = \alpha + \beta (g_{PY,it} - g_{pijt}) + \delta_i + \epsilon_{ijt}
$$

where $$g_{sijt}$$ is the growth rate of the value-added share of industry $$j$$ in country $$i$$ from period $$t$$ to $$t+1$$, $$g_{PYit}$$ is the growth rate of nominal GDP in country $$i$$ from $$t$$ to $$t+1$$, and $$g_{pijt}$$ is the growth rate of the price of industry $$j$$ in country $$i$$ from $$t$$ to $$t+1$$. The $$\delta_i$$ indicates the inclusion of fixed country effects, and $$\epsilon_{ijt}$$ is an error term. This results in a negative estimated coefficient for $$\hat{\beta}$$, meaning that shares tend to shrink when affordability growth is high, and vice versa.

Given that estimation, I then can calculate

$$
s_{ij,2050} = \left(1 + \hat{\alpha} + \hat{\beta} (g_{PYi} - g_{pij}) \right)^{25} s_{ij,2025}.
$$

That gives me the ability to calculate $$\text{Forecast}_i$$ for each country, which differs because the spread of affordability growth across industries differs by country.

For specific countries the drag estimate are (in basis points): Australia (-31), Belgium (-13), Canada (-10), France (-24), Germany (-25), Italy (-27), Japan (-7), Netherlands (-17), South Korea (-31), Spain (-15), Sweden (-102), United Kingdom (-83), and United States (-34). The raw average of those is -32.3 basis points, and I took the liberty of making this the round number of a 35 basis point drag. These numbers are reported again in [Table A.2](/prosperity/18-conclusion/#tab-drivers) as part of the conclusion.

## Linking consumption and production

[Herrendorf, Rogerson, and Valentinyi (2013)](#ref-hrv2013) remains, to me, the best discussion of the link between consumer expenditures shares and industry value-added shares available, and how preferences on the consumer side can influence value-added shares. They rely on a specific form of preferences (constant elasticity of substitution) to demonstrate how this could work, but it's possible to see a more general point. To do this we can rely on one of Marshall's *other* findings about demand, which relates to the derived demand for an input. There are a set of findings about this, and they are sometimes referred to the Hicks-Marshall Laws of Derived Demand (and are different than the Second Law I've been talking about).

A useful way to think about derived demand in this context is to imagine a restaurant which sits between customers and the industries that produce the inputs the restaurant uses to provide the “dining out” consumer good. What we're looking at is the restaurant's demand for inputs, and how that demand responds to changes in consumer demand for dining out.

The derived demand relationship is this

<a id="eq-derived-demand"></a>

$$
\frac{d \ln x_i}{d \ln p^x_i}  = - \left(\epsilon s_i + \phi (1-s_i) \right). \tag{A.25}
$$

The thing on the left if the elasticity of demand for input $$x_i$$ (the output of industry $$i$$) with respect to the price of that input $$p^x_i$$, where the $$x$$ indicates this is the price of the industry product $$i$$ (e.g. fresh asparagus), not the price of the consumer good (e.g. the roasted vegetable platter). The Law of Derived Demand as a general rule tells us that consumer preferences do matter for the demand for industry output used as inputs to making consumer products.

On the right we have how this elasticity is determined. The elasticity is negative (the leading negative sign) because just like for consumers, the restaurant's demand for $$x_i$$ goes down if the price goes up. Everything inside of the parentheses determines how big of an effect the input price has. It depends on $$\epsilon$$, which is the size of the consumer's price elasticity of demand, the same as in ([A.8](/prosperity/04-marshall/#eq-elasticity)). If consumers are more sensitive to the price of the end product, the firm is more sensitive to the price of inputs, all else equal. Why? Because if the consumer is price sensitive then the firm cannot pass along the increased costs of additional inputs to them.

The size of this restaurant's elasticity with respect to input price also depends on $$\phi$$, which is the elasticity of substitution between input $$x_i$$ and the other inputs the restaurant has access to. If this elasticity is big, then it means that it's easy for them to swap in another input (e.g. broccoli for asparagus) and so if the price of input $$i$$ goes up they'll buy less and use something else. But if $$\phi$$ is small, it means they don't have a lot of options, so $$x_i$$ won't adjust by much.

All this is mediated by the size of $$s_i$$, which is the share of input $$i$$ in the restaurant's total costs to begin with. If all they sell is asparagus, $$s_i \approx 1$$, then all that really matters is how consumers respond. If they barely use asparagus at all, $$s_i \approx 0$$, then the only thing that matters is how easy it is to use another option in place of that tiny bit of asparagus.

To relate all this back to the material in the chapter, what I showed you in the data was the elasticity of value-added (industry price times industry quantity) with respect to price was positive, just like I showed you how total expenditure is positively related to the price. The elasticity of value-added with respect to price is

$$
\frac{d \ln p^x_i x_i}{d \ln p^x_i} = 1 + \frac{d \ln x_i}{d \ln p^x_i} = 1 - \left(\epsilon s_i + \phi (1-s_i) \right).
$$

As with consumption spending, this elasticity is positive - value-added goes up when the price goes up, and vice versa - if the elasticity of derived demand is small, or less than one in absolute value. In other words, the data indicate that $$1 - \left(\epsilon s_i + \phi (1-s_i) \right) > 0$$.

To make this all work it has to be that $$\phi$$ tends to be “small” in the sense that

$$
\phi < \epsilon \frac{s_i}{1-s_i}
$$

or that the elasticity of substitution between inputs from different industries must be below some scaled value of the consmer elasticity with respect to the end product. We already established that $$\epsilon$$, the elasticity of consumer demand to the consumer price, was low because of Marshall's Second Law, and we saw that in the data on consumption spending. This puts a cap on the size of $$\phi$$, and as the size of $$\epsilon$$ appears to have gone down and rich economies have maintained the same relationship of price and value-added, it must be that $$\phi$$ remains small or has even gone down as well.

This doesn't have to hold. It's not an necessary implication of ([A.25](/prosperity/06-production/#eq-derived-demand)). It's an implication of the data showing that value-added shares were negatively related to industry affordability growth (and so positively related to industry price changes). The only way that empirical relationship could hold is if the producers of consumers goods weren't willing to alter the industry inputs that go into those products.

Marshall's Second Law is going to affect these derived demands for inputs. As the inputs get more and more affordable that will make the consumer good more affordable, which will lower $$\epsilon$$ via the Second Law ([A.9](/prosperity/04-marshall/#eq-second)). Then, given ([A.25](/prosperity/06-production/#eq-derived-demand)) it must be that the elasticity $$d \ln x_i / d \ln p^x_i$$ falls as well, even if $$\phi$$ remains constant. Exactly how that affects this elasticity depends on $$s_i$$, which depends on the relative price of $$p^x_i$$ compared to other inputs, but not directly on the consumer's price that pushes down $$\epsilon$$ to begin with. Thus, a drop in input prices that keeps their relative prices the same, but which lowers the consumer's price, will lower $$\epsilon$$ and reduce the elasticity $$d \ln x_i / d \ln p^x_i$$ for each input.

## Intermediates and accounting {#app-sub-intermediate}

For any industry $$j$$ we can break down their total costs as follows:

$$
COST_j = COST_{Fj} + COST_{Mj}
$$

where $$COST_{Fj}$$ are factor costs (e.g. labor and capital) and $$COST_{Mj}$$ are the total costs of purchasing intermediate inputs from other industries. Figure 6.2 is a plot of the ratio $$COST_{Mj}/COST_j$$ for each industry in each country in each year, binned up to simplify viewing the data.

The data comes from the Structual Analysis (STAN) database from the [Organization for Economic Co-operation and Development (2025)](#ref-oecd). This includes more detailed breakdowns of industries (e.g. sub and sub-sub-industries) over a shorter period of time than the large industry groupings used earlier in the chapter. It also has more information on the costs faced by these industries, as opposed to just having information on their output.

Calculating the $$COST_{Mj}/COST_j$$ ratio isn't trivial because measuring factor costs gets complicated, and we need factor costs to calculate the total costs in the denominator. Assuming we have just capital and labor, then

$$
COST_{Fj} = COST_{Lj} + COST_{Kj}.
$$

STAN contains a measure of labor compensation which I used for $$COST_{Lj}$$, and this includes both wages and non-wage benefits that industries incur. If there's an issue with measuring labor costs here it's that proprietorships may not report labor costs as wages or benefits, as they might accrue to the proprietor in the form of accounting profits. This is more of an issue in developing countries, and I didn't make any adjustments here to the compensation data to account for it. In some prior work I did on the United States ([Vollrath, 2024](#ref-dv2024)) this did not change labor costs in a significant way.

Capital costs are the problem here, as the firms that do the actual reporting of financial results that are used to form these industry-level totals do not account for capital costs in the way that we economists would like. As mentioned in the chapter the issue is that some compensation for capital is not explicit (e.g. a firm owns a warehouse) and other financing charges (e.g. interest payments) may or may not be associated with using capital. Hence for Figure 6.2 I plotted a series for $$COST_{Mj}/COST_j$$ based on a simple assumption about capital costs.

The assumption used is that $$COST_{Kj}$$ can be measured by the level of gross fixed capital formation done by an industry in that given year. The rationale behind using this relies on thinking that industries are making forward-looking decisions about capital formation, and as such that has information about their actual capital costs. I used a simple version of this in [Vollrath (2024)](#ref-dv2024), while [Baqaee and Malmberg (2025)](#ref-baqmalmberg2025) and [Ding (2025)](#ref-ding2025) provide a more thorough explanation of this approach. The assumption in the latter papers is that if economies are on a balanced growth path (a reasonable asusmption for these rich countries) then gross fixed capital formation is proportional to the actual capital costs, with an adjustment for depreciation. THe simpler version of this is that they are on a balanced growth path and that countries are following the Golden Rule of capital accumulation ([Phelps, 1961](#ref-phelps61)), which is not true. With the Golden Rule, capital formation is exactly equal to capital costs. That's not the right assumption, but deviations from the Golden Rule are not large, so the simplistic assumption I use in the figure is going to be close.

To look at the relationship of intermediate input affordability and intermediate cost shares I turned to other data from [Organization for Economic Co-operation and Development (2025)](#ref-oecd) on the Supply/Use Tables. These contain input/output tables which describe the total sales of inputs from industry $$j$$ to industry $$i$$. Using the terminology established, this means I know the details of

$$
COST_{Mij} = INT_{ji}
$$

or the costs that $$i$$ incurs buying inputs from $$j$$, which are by definition the sales of intermediates by $$j$$ to $$i$$. For each industry $$i$$ I can calculate the cost share of the input from $$j$$ as

$$
\frac{COST_{Mij}}{COST_{Mi}}.
$$

From the STAN data I also know the price of $$j$$'s output, $$g_{pj}$$, so I can calculate affordability growth of the output of industry $$j$$ as

$$
g_{Afford,j} = g_{PY} - g_{pj}
$$

where $$g_{PY}$$ is the growth rate of GDP. In principle I could also substitute $$g_{PQ}$$ here, the growth rate of gross output, but in practice these are so similar there is no important difference. Figure 6.3 plots the growth rate of $$COST_{ij}/COST_{Mi}$$ against the affordability growth rate of the associated industry, $$g_{Afford,j}$$, and just note that this is the change in $$i$$'s share of costs against the price of $$j$$'s output.

In accounting for industry affordability growth I start with the following expression for the growth rate of industry $$j$$'s price

$$
g_{pj} = g_{\mu j} - g_{Aj} + g_{Mj} + g_{Fj}
$$

where $$g_{\mu j}$$ is the growth rate of industry $$j$$'s markup of price over marginal cost, $$g_{Aj}$$ is the growth rate of industry $$j$$'s productivity, and $$g_{Mj}$$ and $$g_{Fj}$$ are the growth rates of costs associated with intermediates and factors. To be specific

$$
g_{Mj} = \sum_{i \in I} \alpha_{ji} g_{pi}
$$

where $$\alpha_{ji}$$ are the cost shares of the input from industry $$i$$ for industry $$j$$, so that $$\alpha_{ji} = COST_{Mji}/COST_j$$. $$g_{pi}$$ is the growth rate of the price of the input from industry $$i$$.

I put all this in terms of the affordability growth of industry $$j$$, meaning I'm looking at

$$
g_{Afford,j} = g_{PY} - g_{pj} = \sum_{i \in I} \alpha_{ji} (g_{PY} - g_{pi}) + g_{Else}.
$$

The summation is the contribution of intermediate input affordability to industry $$j$$'s growth, and note that this depends on their cost shares (the sum of which were going up) and the affordability growth of all the $$i$$ industries that might supply them.

“Everything else” is contained in the $$g_{Else}$$ term, which is

$$
g_{Else} = g_{Aj} - g_{\mu j} + (1- \sum_{i \in I} \alpha_{ji})g_{PY}- g_{Fj}.
$$

This contains productivity growth and markup changes. It also contains this secondary term which captures changes in the affordability of factors of production. To be complete we can write

$$
g_{Fj} = \beta_{jL} g_{w} + \beta_{jK} g_{R}
$$

where the $$\beta$$ terms are the cost shares for labor and capital in industry $$j$$, and $$g_w$$ and $$g_R$$ are the growth rates of wages and capital costs, respectively. Making the mild assumption that the industry costs are homogenous of degree one we have

$$
\sum_{i \in I} \alpha_{ji} + \beta_{jL} + \beta_{jK} = 1
$$

so one can write

$$
g_{Else,j} = g_{Aj} - g_{\mu j} + \beta_{jL} (g_{PY}- g_{w}) + \beta_{jK}(g_{PY}- g_{R}).
$$

Everything else includes the affordability growth rates of labor and capital, along with productivity and markup changes.

To be clear about the data in Figure 6.4, the STAN data does not include the details of the summation for intermediate inputs. It does provide the following aggregate term

$$
g_{pM,j} =  \sum_{i \in I} \frac{COST_{Mji}}{COST_{Mj}} g_{pi}
$$

so that my measure of the contribution of intermediates to affordability growth is

$$
\frac{COST_{Mj}}{COST_j}(g_{PY} - g_{pM}) = \sum_{i \in I} \alpha_{ji} (g_{PY} - g_{pi})
$$

and the calculation of $$g_{Else}$$ is as a residual

$$
g_{Else,j} = g_{Afford,j} - \frac{COST_{Mj}}{COST_j}(g_{PY} - g_{pM}).
$$

The plot in Figure 6.4 is highly simplified to show the patterns. Regressions of the country/industry/year observations on affordability, intermediate contribution, and everything else are all made using the following specification

$$
g_{Xijt} = \alpha + \beta \ln y_{it} + \gamma_{ij} + u_{ijt}
$$

where $$g_{Xijt}$$ is the country ($$i$$), industry ($$j$$), and year ($$t$$) observation of the growth rate of a variable $$X$$, which is either the $$g_{Afford}$$, $$g_M$$, or $$g_{Else}$$ described above. $$y_{it}$$ is relative GDP per capita in country $$i$$ at year $$t$$, and $$\gamma_{ij}$$ are country/industry fixed effects.

[Table A.1](/prosperity/06-production/#tab-accounting-relation) reports the results of these regressions, using clustered standard errors at the country/industry level. The relationship of affordablity growth to GDP per capita is -0.022, which matches the relationship shown in the chapter. Compare that to the relationship of both intermediates and the residual is columns two and three, which by construction must add up to the -0.022 coefficient from column one. Intermediates have an estimated slope of -0.020, meaning they account for essentially all of the overall negative relationship between affordability growth and GDP per capita. The coefficient on residual growth is -0.002, and insignificant at any reasonable level.

<figure class="prosperity-table" id="tab-accounting-relation">
  <figcaption><strong>Table A.1: Relationships of accounting terms and GDP per capita</strong></figcaption>
  <table>
    <thead>
      <tr><th></th><th colspan="3" style="text-align: center;">Dependent variable is growth rate of:</th></tr>
      <tr><th></th><th style="text-align: right;">Affordability</th><th style="text-align: right;">Intermediates</th><th style="text-align: right;">Residual</th></tr>
      <tr><th></th><th style="text-align: right;">\(g_{Afford,j}\)</th><th style="text-align: right;">\(g_{Mj}\)</th><th style="text-align: right;">\(g_{Else,j}\)</th></tr>
    </thead>
    <tbody>
      <tr><td>Log GDP per capita (\(\beta\))</td><td style="text-align: right;">-0.022</td><td style="text-align: right;">-0.020</td><td style="text-align: right;">-0.002</td></tr>
      <tr><td></td><td style="text-align: right;">(0.006)</td><td style="text-align: right;">(0.003)</td><td style="text-align: right;">(0.006)</td></tr>
      <tr><td>Constant (\(\alpha\))</td><td style="text-align: right;">0.038</td><td style="text-align: right;">0.029</td><td style="text-align: right;">0.010</td></tr>
      <tr><td></td><td style="text-align: right;">(0.006)</td><td style="text-align: right;">(0.003)</td><td style="text-align: right;">(0.006)</td></tr>
      <tr><td>Observations</td><td style="text-align: right;">3359</td><td style="text-align: right;">3359</td><td style="text-align: right;">3359</td></tr>
      <tr><td>Partial R-squared</td><td style="text-align: right;">.0818</td><td style="text-align: right;">.0988</td><td style="text-align: right;">.0526</td></tr>
    </tbody>
  </table>
  <p class="table-notes"><strong>Notes:</strong> Country/industry fixed effects are included in all regressions. Data cover 1995 to 2023, dropping any observations with relative GDP per capita below two. Standard errors are clustered at the country/industry level.</p>
</figure>

## References

<ul class="prosperity-references">
  <li id="ref-baqmalmberg2025">Baqaee, David and Hannes Malmberg (2025). "Long-Run Comparative Statics." <a href="https://ideas.repec.org/p/nbr/nberwo/33504.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/33504.html</a></li>
  <li id="ref-ding2025">Ding, Xiang (2025). "Capital Services in Global Value Chains." Working paper.</li>
  <li id="ref-hrv2013">Herrendorf, Berthold, Richard Rogerson, and Ákos Valentinyi (2013). "Two Perspectives on Preferences and Structural Transformation." <em>American Economic Review</em>.</li>
  <li id="ref-oecd">Organization for Economic Co-operation and Development (2025). "OECD Data Explorer." <a href="https://data-explorer.oecd.org/" target="_blank" rel="noopener noreferrer">https://data-explorer.oecd.org/</a></li>
  <li id="ref-phelps61">Phelps, Edmund (1961). "The Golden Rule of Accumulation: A Fable for Growthmen." <em>American Economic Review</em> 51(4), pp. 638– 43.</li>
  <li id="ref-dv2024">Vollrath, Dietrich (2024). "The Elasticity of Aggregate Output with Respect to Capital and Labor." <em>American Economic Journal: Macroeconomics</em> 16(4), pp. 470– 504. <a href="https://ideas.repec.org/a/aea/aejmac/v16y2024i4p470-504.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aejmac/v16y2024i4p470-504.html</a></li>
</ul>
