---
title: "Chapter 17: The risk of growing"
chapter: 17
slug: 17-risk
---

## Preferences for volatility

The claim regarding Marshall's Second Law and the tolerance for volatility comes from an older literature on price instability. Under some simple conditions on consumer demand, it implied that consumers were better off if prices varied a lot over time, and thus that it could be beneficial for governments to allow or even encourage price instability. Those results were all based on measures of consumer surplus (i.e. the area under the demand curve but above the price). [Turnovsky, Shalit, and Schmitz (1980)](#ref-tss1980) started with the observation that consumer surplus is not necessarily the same thing as consumer welfare, in the sense of utility. Their paper addresses the question of how price instability affected welfare in the more standard language of an optimal consumption problem with a utility function and a budget constraint. They linked the effects of price instability to key measures of consumer preferences like risk aversion, price elasticities, and income elasticities.

Using the same notation as in [Chapter 4](/prosperity/04-marshall/), let the choice of consumption of some product be denoted as $$c = c(p)$$, where $$c(p)$$ means it is a function of the price. That consumption choice comes from a choice given some utility function $$U$$ being optimized given a constraint of income $$M$$, the price $$p$$, and all the other prices, captured by the term $$P$$. That consumption choice problem delivers some indirect utility function $$V(M,p,P)$$, and that indirect utility is the measure of welfare that Turnovsky, Shalit, and Schmitz studied.

Standard consumer theory tells us that via Roy's identity we can write

<a id="eq-roy"></a>

$$
c = \frac{- V_p}{V_M} \tag{A.35}
$$

which says that demand for the product is equivalent to the derivative of indirect utility with respect to price (which is negative because we don't like higher prices) divided by the derivative with respect to income. The notation is being a little loose, with $$V_p$$ denoting $$\partial V/\partial p$$, and $$V_M$$ denoting $$\partial V/\partial M$$, but that will make things much more legible going forward.

Mathematically this works just by the definitions of each of the terms. Intuitively, Roy's identity makes more sense if we write it this way,

$$
\frac{V_M M}{V} \left[\frac{p c}{M}\right] = - \frac{V_p p}{V}.
$$

On the left, the term outside the brackets is the elasticity of indirect utility with respect to income, a measurement of how much the consumer benefits from having a little more money overall, knowing they'll split that up across various product. That gets multiplied by the term in the bracket, which is the expenditure share on good $$c$$, and that scales this elasticity by how important the product is at that point to a consumer. On the right is the elasticity of indirect utility with respect to price, telling us how sensitive your utility is to changes in the cost.

Roy's identity says that the sensitivity of welfare to the price of $$c$$ is equivalent to the sensitivity of welfare to total income, scaled by how much you spend on $$c$$ to begin with. A way to think about this is that price changes act in large part like income changes for us as consumers. If I make bacon more expensive, for example, that is kind of like leaving the price of bacon the same but lowering your income. In both cases you have a little less to spend on everything else.

Depending on what you are trying to analyze you can read Roy's identity in several ways. You could use it to say that if the expenditure share is low, then it must also be the case that the elasticity of welfare with respect to price is low. If you don't spend much on $$c$$, then the price of it must not matter to you, naturally. Or, you could read it as saying that if the elasticity of welfare with respect to price is big, then you will spend a lot on that product, because it obviously means a lot to you. Roy's identity just says these concepts are related.

What Turnovsky, Shalit, and Schmitz were interested in was how welfare responded to the *variance* in price. Mathematically, they wanted to solve for something like $$V_{pp} = \partial^2 V / \partial p^2$$ and look at whether it was positive or negative. We know that $$V_p <0$$, or that welfare goes down if the price goes up. The second derivative is asking whether the annoyance of a price increase gets worse or better as the price gets higher. If the annoyance of a price increase goes *down* as the price goes up, then consumers benefit from volatility. Mathematically, the annoyance falls in size (i.e. gets closer to zero) as the price goes up if $$\partial V_p/\partial p > 0$$, which resolves to $$V_{pp} > 0$$.

Think about how that works using Roy's identity. The annoyance is $$V_p$$, and if that goes down (i.e. gets closer to zero), then it must be that the expenditure share on $$c$$ goes down as well, taking the income effect on welfare as given for the moment. If as the price of $$c$$ goes up the annoyance of further increases goes down, and the expenditure share is lower, then it must be that people are responding to the higher price by substituting *away* from $$c$$, insulating themselves from the shocks. In other words, people benefit from volatility in price if they have ready substitutes for products. If you are willing to eat either beans or rice, then you kind of don't care if their prices are volatile, because it means at the store that there is a very good chance that one of them is cheap this week.

The opposite case is when the consumer treats $$c$$ as a complement to other products. In that case, they don't or can't substitute, so as the price goes up, so does their expenditure share. If their expenditure share gets higher, then the annoyance of a further price change, $$V_p$$ is going up in size (i.e. getting more negative), meaning that $$V_{pp} < 0$$. People don't like volatility when they don't have alternatives. If you've read the other sections of the book or chapter notes, you will have some idea already of how this works for rich economies. Because they treat products more and more like complements as they get rich, thanks to Marshall's Second Law, it must be that the like volatility less and less.

We can be more specific about the math. Go back to [A.35](/prosperity/17-risk/#eq-roy) and write it as

$$
V_M c = - V_p
$$

and then differentiate this once with respect to price $$p$$, and then with respect to income, $$M$$

$$
\begin{align*}
V_{Mp} c + V_M c_p &= - V_{pp} \\
	V_{MM} c + V_M c_M &= - V_{pM}.
\end{align*}
$$

Combine those two expressions to eliminate the cross-partial term, as $$V_{Mp} = V_{pM}$$, and you get

$$
V_{pp} = c \left[V_{MM} c + V_M c_M \right] - V_M c_p.
$$

Re-arranging terms will deliver this

$$
V_{pp} = \frac{c V_M}{p} \left[\frac{V_{MM} M}{V_M} \frac{pc}{M} + \frac{c_M M}{c} \frac{pc}{M} - \frac{c_p p}{c}\right]
$$

and the terms in the brackets have natural interpretations.

Starting with the first, define the coefficient of relative risk aversion, $$\theta$$, as

<a id="eq-rra"></a>

$$
\theta \equiv - \frac{V_{MM} M}{V_M} \tag{A.36}
$$

which measures how sensitive consumer welfare is to differences in income. The negative in the definition of $$\theta$$ is because $$V_{MM} < 0$$, meaning there is diminishing marginal utility to income. The benefit of some extra money goes down as you get richer. A crucial point is that this does not mean that richer people are more or less averse to risk. As $$M$$ goes up, it is true that $$V_M$$ goes down, but notice that these two things offset one another in the definition of $$\theta$$. A common assumption is that this relative risk aversion stays constant with income. Rich people dislike risk just as much as poor people, but that means Bill Gates dislikes the idea of losing one million dollars on a coin flip in the same way you or I would dislike losing ten dollars on a coin flip. The statement about people disliking price volatility does *not* depend on this measure of risk aversion changing as people get richer.

The second term to deal with is $$c_M M/c$$, which is the income elasticity of consumption,

$$
\nu \equiv \frac{c_M M}{c}
$$

and measures how much consumption of $$c$$ goes up when income rises but prices stay the same. That coefficient could be bigger or less than one depending on whether the product is considered a luxury or not. Again, the statement about price volatility in the chapter does not depend on this elasticity changing in any specific way.

The last term in the expression to deal with is $$c_p p/c$$, which is the price elasticity of consumption, and that was already defined earlier in ([A.8](/prosperity/04-marshall/#eq-elasticity)), where

$$
\epsilon_c(p) = - \frac{c_p p}{c}.
$$

Finally, to conform with earlier notation let the expenditure share on the product be

$$
s = \frac{cp}{M}
$$

Put everything together and you get

<a id="eq-vpp"></a>

$$
V_{pp} = \frac{c V_M}{p} \left[s(\nu - \theta) + \epsilon_c(p) \right] \tag{A.37}
$$

and we have a statement for the response of welfare to the volatility in price, $$V_{pp}$$. At a minimum, we can put a sign on this, as $$V_M > 0$$ for sure because we get higher welfare from having more income.

How much people benefit from volatility depends on their risk aversion, $$\theta$$, and the nature of their demand for the product, captured by $$s$$, $$\nu$$, and $$\epsilon_c(p)$$. The bigger is risk aversion, all else equal, then the lower is $$V_{pp}$$, meaning people don't like volatility. That makes sense. If people don't like risk in general for their income, then they are going to dislike volatility because it creates the possibility of a price spike that acts a lot like lower income, letting them buy less of everything. But as noted above, we don't need to think that this changed in rich countries. We can just take it as some kind of baseline dislike for risk.

Of more interest are the terms referring to demand for the product itself. The Second Law ([A.9](/prosperity/04-marshall/#eq-second)) says that as the price goes down, so does $$\epsilon_c(p)$$, and people get less sensitive to the price. This will *lower* $$V_{pp}$$ no matter what, meaning people become less tolerant of volatility. If $$\nu < \theta$$, which depending on underlying preferences may or may not be true, then as $$\epsilon_c(p)$$ goes down, the sign of $$V_{pp}$$ can flip from positive when prices are high and so is the price elasticity, to negative. In that case consumers go from preferring volatility in the price of $$c$$, because they have available substitutes, to disliking volatility, because they now treat products more like complements.

The statement in the chapter is not that all products have this stark flip in sign for $$V_{pp}$$, just that the size of $$V_{pp}$$ declines as prices go down. In other words, given Marshall's Second Law it will be the case that consumers benefit less from volatility in price as the price goes down, and in *some* cases that will cause them to go from preferring it to avoiding it.

The leading term $$c V_M/p$$ is also changing as people get rich, scaling the effects of everything else. But note that it isn't obvious how that term changes. The size of $$c$$ will go up as they consume more, and $$p$$ is going down, so those two forces will tend to increase the size of this term. But as people are getting richer and their income is going up, $$V_M$$ is going to go down, as the marginal utility of income falls. It's possible to be more nuanced about this by going back to [A.35](/prosperity/17-risk/#eq-roy) again, where we have that $$V_M = -V_p/c$$, meaning we can write [A.37](/prosperity/17-risk/#eq-vpp) as

$$
-\frac{V_{pp} p}{V_p}  = \left[s(\nu - \theta) + \epsilon_c(p) \right].
$$

The thing on the left is another coefficient of relative risk aversion, but now it is risk aversion with respect to the price of the product, rather than the more generic one with respect to income embedded in $$\theta$$.

It has the same kind of interpretation, but we have to be very careful about the sign of this thing, because $$V_p <0$$ (we don't like it when prices go up). If this overall term is negative, it means people dislike risky prices, and it is negative in this case because higher prices are “bad” and how we react to them is the opposite of income. Again, if Marshall's Second Law holds, then as price goes down in general and $$\epsilon_c(p)$$ goes down, that means that risk aversion to prices goes down, and can flip from liking risky prices (the term on the left is positive) to disliking them (it becomes negative). But regardless of whether it changes sign, Marshall's Second Law says our willingness to take risks with prices goes down with the price of the products. Intuitively, as we get less price sensitive we treat products more like complements, and that means we are less willing to substitute in the face of spikes in the price, and thus we dislike the spikes, even if it means sometimes we get lower prices.

## Input-output networks and the propogation of shocks

The literature on propogation is now quite large, and this is not an exhaustive list. I would point you towards the summaries in [Carvalho (2014)](#ref-carvalho2014) and [Carvalho and Tahbaz-Salehi (2019)](#ref-cts2019) for good primers and introduction to the mathematics, as well as to [Baqaee and Rubbo (2023)](#ref-br2023) for a more generalized view of how shocks propogate. To pick out a few specifics, [Acemoglu et al. (2012)](#ref-acots2012) established perhaps the baseline structure for thinking about these propogation effects used in the literature, drawing in part on ideas in [Horvath (1998)](#ref-horvath1998) and [Horvath (2000)](#ref-horvath2000).

The evidence on industrial sector fluctuations was from [Atalay (2017)](#ref-atalay2017). The specifics of the effects of the Japanese tsunami in 2011 were from [Boehm, Flaaen, and Pandalai-Nayar (2019)](#ref-bfpn2019) and [Carvalho et al. (2021)](#ref-cnst2021).

Figure 17.1 plotted data on fundamental volatility, based on a concept from [Carvalho and Gabaix (2013)](#ref-cg2013). Fundamental volatility was the implied standard deviation of growth in GDP per capita, given the underlying variance of shocks to each industry, weighted by the square of the Domar weight of that industry, which accounts for the size of the industry, and incorporates both the direct and downstream effects of that industry. Let fundamental volatility be denoted as $$\sigma^F_t$$ in a country in a given year $$t$$,

$$
\sigma^F_t = \sqrt{\sum_i \left(\frac{P_{it}Q_{it}}{PY_t}\right)^2 \sigma_i^2},
$$

where $$\sigma_i^2$$ is the variance of affordability growth in industry $$i$$. $$P_{it}Q_{it}$$ is gross output of industry $$i$$ in year $$t$$, and $$PY_t$$ is nominal GDP in year $$t$$. Gross output equates to the total sales or revenues of the industry, as opposed to it's value added. To be more formal,

$$
P_{it}Q_{it} = P_{it} c_{it} + \sum_j COST_{Mji}
$$

where $$P_{it} c_{it}$$ are sales of final goods or services to consumers and $$\sum_j COST_{Mji}$$ are sales of intermediate goods or services to other industries, using the same definition of $$COST_{Mji}$$ from [Chapter 6](/prosperity/06-production/#app-sub-intermediate). In other words, all sales are made either to end users or to industries that use those products to produce other things.

The Domar weight $$P_{it}Q_{it}/PY_t$$ measures the overall impact of an industry on the economy, incorporating not just those sales to end users, but via the sales of intermediates, the impact via influences on other industries. This Domar weight is not quite right, in fact, as it presumes that the economy is efficient in the sense of having no distortions in price due to markups, which does not seem plausible. As [Baqaee and Farhi (2020)](#ref-bf2020) explain, the right concept here are cost-based Domar weights, which capture instead the ratio of total costs accounted for by an industry to total factor costs. While imperfect, the Domar weight and cost-based Domar weights will be highly correlated, so this calculation still provides information. One other note is that $$PY_t = \sum_i P_{it} c_{it}$$, or GDP is equal to the sales of final goods and services to end users, by definition.

In [Carvalho and Gabaix (2013)](#ref-cg2013) $$\sigma_i^2$$ is the variance of total factor productivity. For my application, I use the variance of affordability growth, defined as in ([A.7](/prosperity/03-accounting/#eq-affordability-growth)). That variance is not time-specific, but is calculated over the affordability growth rates from all years included in the data, 1995-2023. Results are not that different if the COVID era is excluded. The Domar weights are calculated using the annual data from the OECD.

What is plotted in the figure is the contribution to fundamental volatility for each country/industry/year. That means the data points included are the items inside the square root sign above,

$$
\left(\frac{P_{it}Q_{it}}{PY_t}\right)^2 \sigma_i^2
$$

where the country is not denoted, $$i$$ is the industry, and $$t$$ is the year.

## Health care spending and buying more life

The points regarding existential risk follow from the straightforward observation that we care both about our consumption and utility at any given point in time, but also about how much time we get to enjoy that level of consumption. It is similar to, but not quite the same, intuition as that of a standard inter-temporal consumption problem. The choices regarding health care appear in [Hall and Jones (2007)](#ref-halljones2007). The key intuition is that even though the marginal utility of income goes to zero as people get richer, the marginal utility of an additional period of life does not, and can even go up. Thus anything that adds or preserves lifespan will be preferred over even small increments to per-period income.

To be more formal, say that the indirect utility of consumption in a given period $$t$$ is $$V(e_t)$$, where $$e_t$$ is their expenditure on consumption goods, and the nominal prices they face are all held constant. Thus their only way to gain or lose utility is via changes in that level of expenditure, and all the relative prices are unchanged. Given that, lifetime utility is

$$
U = \sum_{t=0}^{T} V(e_t)
$$

which means the person receives utility in $$T$$ periods of life. That doesn't have to be actual years of life. You can think of $$T$$ as measuring years of active living or functional life, and therefore the choice is about how much to consume versus how much to invest in staying active and independent.

It's straightforward to add in some sense of time discounting here or savings decisions, meaning future utility counts for less than utility in period zero or that you can increase $$e_t$$ in the future by spending less today, but that doesn't change the logic. Hence to simplify further, presume that the person consumes exactly the same amount in every period. Total utility is

$$
U = T V(e).
$$

The insight from Hall and Jones is that $$T$$ is a choice as much as $$e$$, and there is a trade-off between them. If you spend less $$e$$, in their setting, you spend more money on health care, which raises $$T$$. The price of $$T$$ is $$p_T$$, and that price incorporates the fact that spending on health care gets translated into extra life-span somehow. We don't need a specific price for consumption because we're just worried about total spending. Their budget constraint is thus

$$
M = e + p_T T.
$$

This is a standard utility maximization problem, and the first-order condition sets the ratio of marginal utilities of $$T$$ and $$c$$ equal the ratio of their prices

$$
\frac{V(e)}{T V'(e)} = \frac{p_T}{1},
$$

which with some re-arranging can be written as

$$
\frac{e}{p_T T} = \frac{V'(e) e}{V(e)}.
$$

The ratio on the left is in terms of expenditures on consumption relative to consumption on “life” or health. That is equal to what is a measure of the elasticity of $$V$$ with respect to $$e$$, meaning how sensitive indirect utility is to a little more expenditure on consumption.

From this condition, we see that total expenditures on consumption relative to health will go down (i.e. healthcare spending will go up as a fraction of total spending) if the elasticity of $$V$$ with respect to $$e$$ goes down, or welfare gets less sensitive to consumption.

When will that happen? When people have a high level of $$e$$ already. As $$e$$ goes up, the elasticity goes down, and the spending composition changes to favor health care, and that happens because while the marginal gain from $$e$$ is going down, the marginal gain from extra life does not. The marginal gain of an additional year is always $$V(e)$$, and so that is going *up* as people get richer. It pays more to stay alive longer if consumption is higher. But additional consumption in each year is less valuable if you already have a lot of it.

The condition that ensures this effect is that the elasticity falls as expenditure goes up. To see the specific condition for diminishing marginal utility, take the derivative of the right-hand side with respect to $$e$$, and check for the conditions under which this is negative.

$$
\frac{V''(e) e}{V(e)} + \frac{V'(e)}{V(e)} - \frac{V'(e)^2 c}{ V(e)^2} < 0
$$

which holds when

$$
1 - \frac{V'(e) e}{V(e)} < -\frac{V''(e) e}{V'(e)}.
$$

That ratio on the right measures the curvature of the function $$V$$, and is the definition of the coefficient of relative risk aversion with respect to $$e$$. Because $$V''(e)<0$$, diminishing marginal utility, the term on the right is positive. So the question of whether marginal utility falls “fast enough” to ensure that health care spending goes up as $$e$$ goes up is that people are risk average “enough”.

The elasticity $$V'(e)e/V(e)$$ can only go as low as zero, and it cannot be negative because $$V(e)>0$$ (people like consuming) and $$V'(e)>0$$ (more expenditure adds something to utility). So the biggest the value on the left can be is one. Therefore, if the coefficient of relative risk aversion is bigger than one, then for sure it follows that the elasticity falls as $$e$$ goes up, and health care spending rises relative to other consumption. That condition that $$-V''(e) e / V'(e) > 1$$ is just the definition of being “risk averse”, so in any situation where people are risk averse they would act in this way.

Why does risk aversion matter here when there is no risk, just a choice over $$T$$? Risk aversion is just one way of interpreting the shape of the utility function. The term $$-V''(e) e / V'(e)$$ in general captures the curvature of utility with respect to $$e$$, which could be important if we're thinking about risk, but also is important in thinking about inter-temporal smoothing, or in this case with choosing between lifespan and consumption. The curvature of the function $$V(e)$$ is a statement about whether consumers prefer their consumption spread out, or whether they prefer it concentrated, which is another way of thinking of things as quantities (concentrated) or variety (spread out).

## Existential risk

The broader statements about how people respond to existential risk come from [Jones (2016)](#ref-jones2016) and [Jones (2024)](#ref-jones2024) and follow a similar logic to the health care example, but with a different interpretation of the price of life, $$p_T$$. Now, rather than thinking of picking a specific $$T$$, and being able to live that long for sure through spending on health care, think of picking a survival rate, $$q$$. That is, from time zero forward you have a $$0 < q <1$$ chance of making it to the next period. So for a given $$q$$, your expected lifetime utility is

$$
U = \sum_{t=0}^{\infty} q^t V(e_t)
$$

and in principle you could live forever if you kept getting lucky. We could also put a hard cap on this and not really change anything. Again, assume that your choice about expenditure is that it is the same in every period, $$e_t = e$$, and resolving lifetime utility you get

$$
U = \frac{V(e)}{1-q}
$$

and the higher the survival rate, the higher is lifetime utility.

In Jones' setup, the price of consumption expenditure is that it changes $$q$$. But it doesn't work like healthcare where you are just buying a different kind of product. You can only raise $$q$$ in this setup by not choosing to expend more on consumption, with the idea being that higher spending on consumption raises the risks of dying via environmental, biological, or technological tail risks.

So the budget constraint is over money, but you can think of it as being over time or effort. So let the budget be $$H = p_e e + q$$, where $$H$$ are the hours of effort you have to spend. You can spend those hours working or doing R&D or investing in risky projects, and those hours then deliver $$e$$ in expenditure, with $$p_e$$ being the time cost of one unit of consumption expenditure (like the inverse of the wage). $$q$$ here is assumed to have a straight one-to-one relationship with effort. Every hour you *don't* spend raising consumption expenditure leads to a higher chance of surviving, $$q$$.

Set up the typical first-order condition and we have

$$
\frac{V'(e)/(1-q)}{-V(e)/(1-q)^2} = \frac{p_e}{1}
$$

where the left-hand side is the ratio of marginal utility from expenditure and survival, respectively. Resolve this to

$$
-\frac{V'(e)e}{V(e)} = \frac{p_e e}{1/(1-q)}.
$$

This has the same structure as the healthcare problem from the prior section, and it again depends on the elasticity of the $$V(e)$$ function, which we established probably goes down as consumption expenditures go up. On the left is the new ratio of expenditures, although in this case think of them in terms of time, not dollars. The term in the denominator of the right-hand side is the expected years of life, $$1/(1-q)$$.

When expenditures $$e$$ are high already and the elasticity is low, then this says that the ratio of risky effort on more consumption, $$p_e e$$, will be low relative to the expected years of life, $$1/(1-q)$$. In other words, in situations with high expenditure it will make sense for people to put in low effort at raising consumption further by making risky investments, and instead ensuring expected life span remains long. An alternative interpretation is that when expenditures are already high, the optimal choice of $$q$$ is “big”.

## References

<ul class="prosperity-references">
  <li id="ref-acots2012">Acemoglu, Daron, Vasco M. Carvalho, Asuman Ozdaglar, and Alireza Tahbaz-Salehi (2012). "The Network Origins of Aggregate Fluctuations." <em>Econometrica</em> 80(5), pp. 1977– 2016. <a href="https://ideas.repec.org/a/ecm/emetrp/v80y2012i5p1977-2016.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ecm/emetrp/v80y2012i5p1977-2016.html</a></li>
  <li id="ref-atalay2017">Atalay, Enghin (2017). "How Important Are Sectoral Shocks?." <em>American Economic Journal: Macroeconomics</em> 9(4), pp. 254– 280. <a href="https://ideas.repec.org/a/aea/aejmac/v9y2017i4p254-80.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aejmac/v9y2017i4p254-80.html</a></li>
  <li id="ref-bf2020">Baqaee, David Rezza and Emmanuel Farhi (2020). "Productivity and Misallocation in General Equilibrium." <em>The Quarterly Journal of Economics</em> 135(1), pp. 105– 163. <a href="https://ideas.repec.org/a/oup/qjecon/v135y2020i1p105-163..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v135y2020i1p105-163..html</a></li>
  <li id="ref-br2023">Baqaee, David Rezza and Elisa Rubbo (2023). "Micro Propagation and Macro Aggregation." <em>Annual Review of Economics</em> 15(1), pp. 91– 123. <a href="https://ideas.repec.org/a/anr/reveco/v15y2023p91-123.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/anr/reveco/v15y2023p91-123.html</a></li>
  <li id="ref-bfpn2019">Boehm, Christoph E., Aaron Flaaen, and Nitya Pandalai-Nayar (2019). "Input Linkages and the Transmission of Shocks: Firm-Level Evidence from the 2011 Tohoku Earthquake." <em>The Review of Economics and Statistics</em> 101(1), pp. 60– 75. <a href="https://ideas.repec.org/a/tpr/restat/v101y2019i1p60-75.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/tpr/restat/v101y2019i1p60-75.html</a></li>
  <li id="ref-cg2013">Carvalho, Vasco M. and Xavier Gabaix (2013). "The Great Diversification and Its Undoing." <em>American Economic Review</em> 103(5), pp. 1697– 1727. <a href="https://ideas.repec.org/a/aea/aecrev/v103y2013i5p1697-1727.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v103y2013i5p1697-1727.html</a></li>
  <li id="ref-carvalho2014">Carvalho, Vasco M. (2014). "From Micro to Macro via Production Networks." <em>Journal of Economic Perspectives</em> 28(4), pp. 23– 48. <a href="https://ideas.repec.org/a/aea/jecper/v28y2014i4p23-48.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/jecper/v28y2014i4p23-48.html</a></li>
  <li id="ref-cts2019">Carvalho, Vasco M. and Alireza Tahbaz-Salehi (2019). "Production Networks: A Primer." <em>Annual Review of Economics</em> 11(1), pp. 635– 663. <a href="https://ideas.repec.org/a/anr/reveco/v11y2019p635-663.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/anr/reveco/v11y2019p635-663.html</a></li>
  <li id="ref-cnst2021">Carvalho, Vasco M., Makoto Nirei, Yukiko U. Saito, and Alireza Tahbaz-Salehi (2021). "Supply Chain Disruptions: Evidence from the Great East Japan Earthquake." <em>The Quarterly Journal of Economics</em> 136(2), pp. 1255– 1321. <a href="https://ideas.repec.org/a/oup/qjecon/v136y2021i2p1255-1321..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v136y2021i2p1255-1321..html</a></li>
  <li id="ref-halljones2007">Hall, Robert E. and Charles I. Jones (2007). "The Value of Life and the Rise in Health Spending." <em>The Quarterly Journal of Economics</em> 122(1), pp. 39– 72. <a href="https://ideas.repec.org/a/oup/qjecon/v122y2007i1p39-72..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v122y2007i1p39-72..html</a></li>
  <li id="ref-horvath1998">Horvath, Michael (1998). "Cyclicality and Sectoral Linkages: Aggregate Fluctuations from Independent Sectoral Shocks." <em>Review of Economic Dynamics</em> 1(4), pp. 781– 808. <a href="https://ideas.repec.org/a/red/issued/v1y1998i4p781-808.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/red/issued/v1y1998i4p781-808.html</a></li>
  <li id="ref-horvath2000">Horvath, Michael (2000). "Sectoral shocks and aggregate fluctuations." <em>Journal of Monetary Economics</em> 45(1), pp. 69– 106. <a href="https://ideas.repec.org/a/eee/moneco/v45y2000i1p69-106.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/eee/moneco/v45y2000i1p69-106.html</a></li>
  <li id="ref-jones2016">Jones, Charles I. (2016). "Life and Growth." <em>Journal of Political Economy</em> 124(2), pp. 539– 578. <a href="https://ideas.repec.org/a/ucp/jpolec/doi10.1086-684750.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ucp/jpolec/doi10.1086-684750.html</a></li>
  <li id="ref-jones2024">Jones, Charles I. (2024). "The AI Dilemma: Growth versus Existential Risk." <em>American Economic Review: Insights</em> 6(4), pp. 575– 590. <a href="https://ideas.repec.org/a/aea/aerins/v6y2024i4p575-90.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aerins/v6y2024i4p575-90.html</a></li>
  <li id="ref-tss1980">Turnovsky, Stephen J, Haim Shalit, and Andrew Schmitz (1980). "Consumer&#x27;s Surplus, Price Instability, and Consumer Welfare." <em>Econometrica</em> 48(1), pp. 135– 152. <a href="https://ideas.repec.org/a/ecm/emetrp/v48y1980i1p135-52.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ecm/emetrp/v48y1980i1p135-52.html</a></li>
</ul>
