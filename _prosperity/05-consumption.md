---
title: "Chapter 5: Consumption patterns in rich economies"
chapter: 5
slug: 05-consumption
---

The OECD consumption data ([Organization for Economic Co-operation and Development, 2025](#ref-oecd)) includes, as referenced in the text, either twelve large consumption categories or forty-seven small ones, each of which is a sub-category of one of the twelve large ones. Not every country reports data on every sub-category.

The OECD data reports nominal spending in each category, and also reports a value for total nominal spending by a country in a given year. When computing shares of expenditure I use this reported value for total nominal spending (as opposed to summing up the individual categories). This avoids the issue that some countries may report total nominal spending to the OECD, but not report nominal spending on all categories and hence the sum of category spending may not equal the total.

I'm using the data classified according to the older COICOP (Classification of Individual Consumption According to Purpose) standard, and not the newer 2018 COICOP one. The reason is that data under the old classification is available for more countries (not all have updated to the 2018) and for more years (the 2018 classifiation data only goes back to 1995). For the purposes of what I'm doing in this chapter, the distinctions are not terribly important, and you get the same kind of results using the limited 2018 data. One major distinction between the classifications is that communications are broken down in 2018 into information and comms equipment, software excluding games, and information and comms services, while the older standard has them broken down into postal services, telephone and telefax equipment, and telephone and telefax services. You can see the obvious technological inertia in the older standard. It's not that the old standard wasn't counting spending on, for example, a mobile phone plan. It's just that it was lumped under the telephone and telefax service category.

In Figures 5.1 and 5.2 I am normalizing the OECD values so that what is reported is equal to one when GDP per capita equals one. The idea is not to change the relationship of the variable (price, quantity) with GDP per capita, but simply to rescale it so that it is centered around one at the baseline.

To do that I run this simple regression

$$
q_{jt} = \alpha + \beta y_{jt} + \varepsilon_{jt}
$$

where $$q_{jt}$$ is the de-meaned (by country) measure of the food index divided by population in country $$j$$ for year $$t$$. $$y_{jt}$$ is the de-meaned (by country) relative GDP per capita for the same. Using those estimation results I rescale the data so that the modified value of $$q_{jt}$$ is

$$
\hat{q}_{it} = \frac{q_{jt}}{\hat{\alpha}+\hat{\beta}} = \frac{\hat{\alpha}+\hat{\beta}y_{jt}}{\hat{\alpha}+\hat{\beta}} \tag{A.20}
$$

so that when $$y_{jt} = 1$$ so does $$\hat{q}_{it}$$.

Because nominal spending per capita is not an index the values are more disparate and in place of the above I run the following regressions

$$
\ln e_{jt} = \alpha + \beta \ln y_{jt} + \varepsilon_{jt}
$$

where $$\ln e_{jt}$$ is the de-meaned log of nominal expenditure per capita, and $$\ln y_{jt}$$ is the de-meaned log of relative GDP per capita. With that result I then create a modified value for $$e_{jt}$$ using

$$
\hat{e}_{jt} = e^{\ln e_{jt} - \alpha}.
$$

## More refined data

I used more detailed Personal Consumption Expenditure (PCE) information from the BEA for the United States to look at the same kind of relationship between growth in expenditure shares and affordability growth at lower levels of disaggregation. The data come from the “U20404” series (PCE prices) and “U20405” (PCE expenditure). The one issue with this data is that there isn't a definitive level of disaggregation one can look at, as all of consumer spending is nested under the total, and then into goods or services, and then goods are sub-divided into durables and non-durables, and so on, with services also having sub-levels. At some points the consumption data is seven layers deep (a sub-sub-sub-sub-sub-sub-category of total expenditures), but not all the categories go this deep.

For clarity, I plotted the data at the lowest possible level, regardless of whether that was four, five, six, or seven levels deep. That leads to 204 separate categories of consumption. That gets down to “Vegetables (fresh)”, “Watches”, and “Parking fees and tolls” in terms of detail.

<figure class="prosperity-figure" id="fig-usa-affordshare">
  <img src="/assets/images/prosperity/Rich-App5-Fig1.png" alt="Affordability growth and expenditure share growth are negatively related at more refined levels">
  <figcaption><strong>Figure A.1: Affordability growth and expenditure share growth are negatively related at more refined levels</strong></figcaption>
  <p class="figure-notes">Note: Expenditure and price data is from <a href="#ref-bea">Bureau of Economic Analysis (BEA) (2025)</a>, with authors calculations.</p>
</figure>

[Figure A.1](/prosperity/05-consumption/#fig-usa-affordshare) plots the growth in expenditure share against affordability growth for those 204 categories with data running from 1959 to 2019. The negative relationship holds up even at these more refined levels of definition. It is noisier than the OECD data at a higher level. Some of the data points to the far right had high affordability growth and positive growth in expenditure share. Most of those data points are coming from “computer software and accessories” and “personal computers/tablets and peripherals” in the period from 1985-2005. Expenditure flowed towards products with high affordability growth when those products were new and when their initial expenditure shares were essentially zero. For more established products the negative relationship of affordability growth and expenditure share change remained. After 2005 even the categories related to computers started to fall into the negative pattern.

## Income effects

Using food to illustrate how expenditure shares fall in response to affordability growth is not novel, but it does raise the question of how to interpret that relationship. I'm obviously focused on Marshall's Second Law, which is about the relative price of food changing (a substitution effect), but one might instead suspect that there are income effects at work. The distinction is that an income effect would imply that food's share of expenditure (for example) falls not because food gets more affordable but because everything gets more affordable.

There is a deep literature trying to disentangle whether changes in spending like this - for food and for other products - are the result of income effects or substitution effects, meaning relative price changes like what I'm using as an explanation. I am going to do a great disservice to many papers in this literature, but the following are just some of the key ones. [Herrendorf, Rogerson, and Valentinyi (2013)](#ref-hrv2013) and [Herrendorf, Rogerson, and Valentinyi (2014)](#ref-hrv2014) are two important sources to understand many issues with distinguishing income from substitution effects, and how measurement of spending (from the consumer or producer perspective) can influence the answer one gets. They are also excellent sources for other papers associated with the attempt to distinguish substitution from income effects. One of the key things that arises in this literature is that the choice of how to model preferences tends to influence how important the two forces are. Just as an example, [Swiecki (2017)](#ref-swiecki2017) establishes that substitution effects drive the shift out of agriculture (which is different than the change in food expenditure) while [Comin, Lashkari, and Mestieri (2021)](#ref-clm2021) establish that income effects predominate. [Alder, Boppart, and Müller (2022)](#ref-abm2022) provide an alternative model that nests many others and find that income effects help explain longer historical shifts.

One reason I think that income effects aren't of first order importance here is that I'm concerned with countries that are already rich. Income effects might be a strong explanation for why expenditure shares on food historically fell from around 75% of spending to 50% or to 25%. But once food ceased to be the predominant portion of spending I don't know that strong income effects make sense, even if in principle that force still exists. The above literature is also concerned with the broad transitions from agriculture toward manufacturing, and then the decline of manufacturing and rise of services. At lower levels of dis-aggregation the presence of strong income effects makes less sense, and those historical forces have for the most part run their course in these rich countries.

## Estimating the relationship of expenditure and affordability

The summary statistic I use for the relationship of expenditure shares and affordability growth is based on work by [Lent and Dorfman (2009)](#ref-Lent2009UsingAW). They have a different purpose for this statistic, which is trying to approximate a Lloyd-Moulton price index ([Lloyd, 1975](#ref-lloyd1975); [Moulton, 1996](#ref-moulton1996constant)), which is itself a way of approximating a Fisher price index. The Fisher price index is the kind of index used by national statistical agenices in their calculation of real GDP, and hence an approximation that is less demanding on the data, as these approximations are, is a useful tool.

I'm leveraging the Lent and Dorfman method to recover a statistic used by them to fit their approximation to the Fisher index. Showing the math behind this first will allow for a better explanation of what I'm recovering from this statistic. The Fisher price index can be approximated as follows

<a id="eq-fisher-approx"></a>

$$
P_F \approx \sigma \Pi_{j \in J} \left(\frac{p_{j,t}}{p_{j,t-1}}\right)^{s_{j,t-1}} + (1-\sigma)\sum_{j \in J} s_{j,t-1} \frac{p_{j,t}}{p_{j,t-1}}. \tag{A.21}
$$

This is a weighted sum of two separate price indices, where the weight is $$\sigma$$. That $$\sigma$$ is the statistic I report in the chapter and as can be seen here it serves as a measure of how “close” to the two hypothetical price indices that actual Fisher index, $$P_F$$, is in the data. The Fisher index is taken by me to the be true price index, in that it is what is used by statistical agencies to measure growth. The $$\sigma$$ tells me whether that true behavior is better approximated by the first hypothetical index or the second, or somewhere in between. Simplifying the notation

$$
P_F \approx \sigma P_G + (1-\sigma) P_L,
$$

where $$P_G$$ is the geometric weighted average of price growth, and $$P_L$$ is the arithmetic weighted average of price growth, known as a Laspeyres index. $$P_G$$ is the price index that would apply if all the price elasticities for all the goods were equal to one and the expenditure shares were constant in response to price changes. $$P_L$$ is is the price index that would be appropriate if elasticities were close to zero.

The Fisher index according to the standard formula can be written as

$$
P_F = \sqrt{P_P P_L}
$$

where the Paasche index is

$$
P_P = \left(\sum_{j \in J} s_{j,t} (p_{j,t}p_{j,t-1})^{-1}\right)^{-1}
$$

and the Laspeyres $$P_L$$ is as defined above. The Fisher is a geometric mean of the Paasche and Laspeyres.

From the OECD consumption data I can calculate $$P_F$$, $$P_L$$, and $$P_G$$ for a given country year, and I do this over the set of 47 sub-categories of consumption. I can do this using the 12 larger categories and get a similar (and in fact stronger) results. Given the price indices I calculate $$\sigma$$ as

<a id="eq-sigma"></a>

$$
\sigma = \frac{P_F - P_L}{P_G - P_L}. \tag{A.22}
$$

One can interpret this $$\sigma$$ as a rough estimate of an elasticity of substitution, if one assumed that the products are all part of a constant elasticity of substitution (CES) utility function. You do not have to make that assumption, though. I prefer to just think of $$\sigma$$ as an index of how sensitive real consumption is to prices. If $$\sigma$$ is close to one, real consumption must be somewhat sensitive, as that means the Fisher index is approximated well by the geometric one, which is the right index to use for consumers whose expenditure shares don't respond to prices. If $$\sigma$$ gets closer to zero, then real consumption must be somewhat insensitive to price, as it means the Fisher is better approximated by the Laspeyres.

A reason to avoid the elasticity of substitution interpretation is that CES utility assumes that people do not obey Marshall's Second Law, in the sense that their expenditure response to price is the same no matter how big consumption gets. At the same time, one can see finding that the estimate of $$\sigma$$ falls with GDP per capita as evidence that the elasticity parameter in the CES went down as countries got richer, which is consistent with Marshall's Second Law.

## References

<ul class="prosperity-references">
  <li id="ref-abm2022">Alder, Simon, Timo Boppart, and Andreas Müller (2022). "A Theory of Structural Change That Can Fit the Data." <em>American Economic Journal: Macroeconomics</em> 14(2), pp. 160– 206. <a href="https://ideas.repec.org/a/aea/aejmac/v14y2022i2p160-206.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aejmac/v14y2022i2p160-206.html</a></li>
  <li id="ref-bea">Bureau of Economic Analysis (BEA) (2025). "National Income Product Accounts." <a href="https://www.bea.gov" target="_blank" rel="noopener noreferrer">https://www.bea.gov</a></li>
  <li id="ref-clm2021">Comin, Diego, Danial Lashkari, and Martí Mestieri (2021). "Structural Change With Long‐Run Income and Price Effects." <em>Econometrica</em> 89(1), pp. 311– 374. <a href="https://ideas.repec.org/a/wly/emetrp/v89y2021i1p311-374.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/wly/emetrp/v89y2021i1p311-374.html</a></li>
  <li id="ref-hrv2013">Herrendorf, Berthold, Richard Rogerson, and Ákos Valentinyi (2013). "Two Perspectives on Preferences and Structural Transformation." <em>American Economic Review</em>.</li>
  <li id="ref-hrv2014">Herrendorf, Berthold, Richard Rogerson, and Ákos Valentinyi (2014). "Growth and Structural Transformation." In <em>Handbook of Economic Growth</em>, pp. 855– 941. Elsevier. <a href="https://ideas.repec.org/h/eee/grochp/2-855.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/eee/grochp/2-855.html</a></li>
  <li id="ref-Lent2009UsingAW">Lent, Jan Van and Alan H Dorfman (2009). "Using a weighted average of base period price indexes to approximate a superlative index." <em>Journal of Official Statistics</em> 25, pp. 139– 149.</li>
  <li id="ref-lloyd1975">Lloyd, P. J. (1975). "Substitution Effects and Biases in Nontrue Price Indices." <em>The American Economic Review</em> 65(3), pp. 301– 313. <a href="http://www.jstor.org/stable/1804835" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1804835</a></li>
  <li id="ref-moulton1996constant">Moulton, Brent R (1996). "Constant elasticity cost-of-living index in share relative form." <em>Bureau of Labor Statistics, Washington DC, December</em>.</li>
  <li id="ref-oecd">Organization for Economic Co-operation and Development (2025). "OECD Data Explorer." <a href="https://data-explorer.oecd.org/" target="_blank" rel="noopener noreferrer">https://data-explorer.oecd.org/</a></li>
  <li id="ref-swiecki2017">Swiecki, Tomasz (2017). "Determinants of Structural Change." <em>Review of Economic Dynamics</em> 24, pp. 95– 131. <a href="https://ideas.repec.org/a/red/issued/14-247.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/red/issued/14-247.html</a></li>
</ul>
