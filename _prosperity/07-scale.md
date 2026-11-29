---
title: "Chapter 7: From productivity to scale"
chapter: 7
slug: 07-scale
---

The collaboration of David Baqaee and Emmanuel Farhi was very fruitful, and continues to spawn research even though Farhi tragically passed away in 2020. I have found the work in [Baqaee and Farhi (2020)](#ref-bf2020) to be central, while also finding their early [Baqaee and Farhi (2019)](#ref-bfshortnote) to be helpful as an introduction. [Baqaee and Rubbo (2023)](#ref-br2023) is a more recent overview of the approach. The paper by [Baqaee, Farhi, and Sangani (2024)](#ref-bfs2023) directly studies the effects of scale on the economy, and as part of that provides an understanding of why productivity growth (or rather declines in marginal cost) might be less important as countries get rich.

As noted, the arguments regarding the switch from productivity to scale are not binary. And it remains the case that scale would play some role in productivity growth itself, which is at the heart of most models of growth, as in [Romer (1986)](#ref-romer1986) and [Aghion and Howitt (1992)](#ref-aghionhowitt1992), where firms have to engage in costly efforts to come up with new ideas that raise productivity. Romer's original model is actually closer to what I have in mind in the chapter, as he conceives of growth entirely through the expansion of varieties. Scale, in his model, affects the ability of the economy to come up with the ideas for new varieties (more brains, more ideas) rather than through market size, per se, but the concepts are not that different. The standard Schumpeterian models built from Aghion and Howitt's are more about pure productivity improvements within firms, although of course there are plenty of modern models that incorporate both dimensions.

So the key distinction in the chapter is that these scale effects on productivity have dimished in importance because of the lack of pass-through, while there remain these latent effects of scale on growth coming from the “pure” effect of more customers acting against fixed costs of firms, which is how [Baqaee, Farhi, and Sangani (2024)](#ref-bfs2023) approach things, taking productivity growth as a given.

## Pass-through and productivity growth

In the [chapter notes 4](/prosperity/04-marshall/) I derived a number of things based on a simple firm-level profit-maximization problem, and among those were the markup ([A.15](/prosperity/04-marshall/#eq-markup)), which because of the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) went up as a product got more affordable. Those notes also established in ([A.16](/prosperity/04-marshall/#eq-markup-effect)) that the markup rose as marginal costs went down, and the pass-through effect ([A.18](/prosperity/04-marshall/#eq-passthrough-effect)) which said that pass-through was less than one. The evidence from [Döpper et al. (2025)](#ref-dmms2025) cited in the chapter is consistent with all of these relationships, with the additional benefit that the authors allowed for the possibility of other drivers of low pass-through and high markups, such as demographics or marketing efforts, but could find no evidence that those mattered.

The impact on growth takes some algebra to see. Based on the definition of ([A.17](/prosperity/04-marshall/#eq-passthrough)) and ([A.16](/prosperity/04-marshall/#eq-markup-effect)) it would be the case that passthrough, $$\rho$$, is equal to

$$
\rho = 1 - \frac{1}{\epsilon_c(p)-1}\frac{\epsilon_c'(p)p}{\epsilon_c(p)}.
$$

As $$\epsilon_c(p)$$ gets smaller and closer to one (but remains above one), pass-through gets smaller, or $$\rho$$ goes towards zero. Thus because of the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) pass-through goes to zero as a product gets more affordable.

If we use the affordability approach to understanding growth from ([A.6](/prosperity/03-accounting/#eq-gy-affordability))

$$
g_Y = \sum_{j \in J} s_j (g_{PY}-g_{pj})
$$

where $$s_j$$ are the expenditure shares and $$g_{pj}$$ are the growth rates of individual prices. The term in the parentheses is affordability growth of an individual product (nominal income growth minus the price growth).

The growth rate of the price is

$$
g_{pj} = \rho_j g_{mj}
$$

where $$\rho_j$$ is the pass-through for firm or product $$j$$ and $$g_{mj}$$ is the growth rate of marginal costs for that firm or product. Hence GDP growth is

$$
g_Y = \sum_{j \in J} s_j (g_{PY} -\rho_j g_{mj}).
$$

If you hold constant all the $$g_{mj}$$ terms then as the $$\rho_j$$ terms decline due to continued affordability growth the growth rate $$g_Y$$ declines even though nothing changed in the underlying growth of marginal costs. Consider all firms having some change to marginal costs such that $$\rho_j g_{mj}$$ is identical for all firms. In that case all the relative prices in the economy should remain identical. If all $$\epsilon_c(p)$$ relies on is the relative price, then this should not change the elasticity, the markup, or pass-through. But if Marshall's Second Law holds in some absolute sense, then even if all the relative prices stay the same it should be the case that $$\epsilon_c(p)$$ goes down for each product, which in turn would raise the markup for each and lower pass-through for each. My argument in the chapter relies on this assumption that Marshall's Second Law applies in absolute terms to each product, and not just to relative prices. Hence even if relative prices stay the same it should be that pass-through goes down and $$g_Y$$ declines even if $$g_{mj}$$ remain identical. In that sense technological changes affecting $$g_{mj}$$ become less relevant to growth as countries get richer.

The pro-competitive and reallocation effects described in the chapter can be described loosely within this structure. The pro-competitive effect says that what matters for a firm's $$\rho_j$$ is their relative affordability. If firm $$j$$ doesn't change, but all the other firms lower their price, then $$p_j$$ would be relatively high, and the implication of the Second Law is that this would raise $$\epsilon_c(p)$$, lower the markup, and hence increase $$\rho_j$$. In that sense it is pro-competitive in increasing the pass-through of firm $$j$$'s marginal costs to their price, and hence to the growth rate.

The reallocation effects refer to changes in $$s_j$$ expenditure shares that occur. This relies on the idea that there is variance across firms in their price, elasticity, markup, and pass-through. Say that all firms start with identical prices, but then some firms have lower $$g_{pj}$$, meaning that they have more rapid affordability growth than other firms. Anything that increase the share $$s_j$$ of spending on those firms with rapid affordability growth (and lowers it on those with high $$g_{pj}$$) will raise growth, $$g_Y$$.

By the ([A.9](/prosperity/04-marshall/#eq-second)) it must be the case that firms with lower $$g_{pj}$$ have a higher markup ([A.15](/prosperity/04-marshall/#eq-markup)), and vice versa. Any reallocation that shifts spending towards the high-markup firms and away from low-markup firms raises growth. In this case the higher markup is coincident with lower $$g_{pj}$$ growth, and as each firm started with an identical price (and hence identical markup and pass-through) it would have to be that the lower $$g_{pj}$$ was due to lower $$g_{mj}$$ growth. That means reallocation is shifting sales towards firms with lower marginal cost growth (for whatever reason, technology, factor costs, inputs, etc.). But it is the difference in affordability growth this creates, not productivity growth per se, that makes this reallocation positive for economic growth.

## The role of scale {#sec-scale}

None of the above relies on scale or varieties, other than noting that there were $$J$$ varieties or firms. The full effect of scale and variety comes from mechanisms that go back to [Krugman (1979)](#ref-krugman1979). The core idea is not hard to understand. If each variety requires a fixed cost to introduce (e.g. R&D, construction costs, marketing) of $$F_j$$, the firm has a marginal cost of $$m_j$$, and can charge a markup of $$\mu_j$$, then to make introduction of the product viable we need

$$
(\mu_j -1)  m_j Q_j \geq F_j
$$

where $$Q_j$$ are the number of units of the product that can be sold. The determination of $$Q_j$$ and the conditions on entry can be understood in several ways, each dependent on the nature of preferences. If people have some preference for variety, then each person in the economy will want to buy *some* amount of the product, call it $$q_j$$ per person, and with $$N$$ people, the condition becomes

$$
(\mu_j -1)  m_j q_j N \geq F_j
$$

and hence products are introduced if

$$
N \geq \frac{F_j}{(\mu_j -1) m_j q_j},
$$

or if the population size or customer base is big enough. Depending on context, one can interpret this as a national population (perhaps if thinking about a new flavor of beer sold by Coors) or a local population (if we are thinking of a restaurant). Either way, the scale of the number of customers matters. If you think of firms or products as having a distribution of values for $$F_j$$, $$m_j$$, $$\mu_j$$, or $$q_j$$, it becomes the case that increasing $$N$$ will increase the number of firms or varieties that are viable.

That tells us that scale matters for the number of varieties that are viable, but not how that translates to growth or welfare. This is less straightfoward, as the above statement for $$g_Y$$ takes $$J$$ as given, and it isn't obvious how we should adapt that statement about GDP growth to allow for $$J$$ to increase, as this necessarily must change the values of $$s_j$$ (which in the above equation are implicitly held constant). The explanation here follows [Feenstra (1994)](#ref-feenstra1994), and involves slightly more structure than used previously.

Assume that people's preferences can be captured (at least locally at a moment in time) by a constant elasticity of substitution (CES) utility function. Under standard derivations, the price index for $$J$$ goods is

$$
P_J = \left(\sum_J \theta_j p_j^{1-\sigma} \right)^{1/(1-\sigma)}
$$

where $$\theta_j$$ are preference weights, $$p_j$$ are the individual prices, and $$\sigma$$ is the elasticity of substitution. Given this price index and a fixed set of $$J$$ goods, then the relative size of $$P_J$$ from one period is

$$
\frac{P_{J,t+1}}{P_{Jt}} = \Pi_J \left(\frac{p_{j,t+1}}{p_{jt}}\right)^{s_j}
$$

which if you take logs of both sides just reduces to

$$
g_{P}^J = \ln P_{J,t+1} - \ln P_{Jt} = \sum_J s_j (\ln p_{j,t+1} - \ln p_{jt}) = \sum_J s_j g_{pj}.
$$

That should look sort of familiar. It's just the expenditure share weighted growth rate of the price. If we subtracted this from $$g_{PY}$$, we'd get back our exact statement for $$g_Y$$ from above. Feenstra's setup with CES isn't doing anything different than what we've already seen.

Where he advances is in noting how things would work if we bump the number of varieties, $$J$$, up. If we had $$J+1$$ varieties (or more), then the right relative size of the price indices would be $$P_{J+1,t+1}/P_{Jt}$$, which accounts for both the change in time and the change in varieties. Feenstra does some simple algebra:

$$
\frac{P_{J+1,t+1}}{P_{Jt}} = \frac{P_{J+1,t+1}}{P_{J,t+1}} \frac{P_{J,t+1}}{P_{Jt}}.
$$

These two ratios on the right hand side tell us different things. The first ratio is the price index of *all* goods in period $$t+1$$ relative to the price index calculated just over the $$J$$ old goods, but at those same $$t+1$$ prices. We'll play with that in a moment. The second ratio is just the relative price of the same $$J$$ goods from $$t$$ to $$t+1$$. That's just the regular old kind of calculation we'd do if there were no new products.

Flip that first fraction over for now, and evaluate it as

$$
\frac{P_{J,t+1}}{P_{J+1,t+1}} = \left(\frac{\sum_J \theta_j p_{j,t+1}^{1-\sigma}}{\sum_{J+1} \theta_j p_{j,t+1}^{1-\sigma}}\right)^{1/(1-\sigma)} = s_{J,t+1}^{1/(1-\sigma)}
$$

where $$s_{J,t+1}$$ is the expenditure share on the $$J$$ old products at time $$t+1$$. It's measuring how much the individual continued to spend on the things that were available last period. Note that $$s_{J,t+1} \leq s_{J,t} = 1$$ by construction. Last period we must have spent all of our income on the $$J$$ goods, and in period $$t+1$$ we can, at *most*, spend all of our income on the $$J$$ products. If we buy *any* of the new variety, however, then it must be that $$s_{J,t+1} < 1$$.

Put this back into the prior equation, and then take logs of both sides

$$
g_P^{J+1} = \ln P_{J,t+1} - \ln P_{Jt} = \ln P_{J,t+1} - \ln P_{Jt} + \frac{1}{\sigma-1} \ln s_{J,t+1} = g_{P}^J + \frac{1}{\sigma-1} \ln s_{J,t+1}.
$$

The growth rate of the actual price index with $$J+1$$ goods, $$g_P^{J+1}$$, is equal to the growth rate of the price index for the $$J$$ existing goods, $$g_{P}^J$$, plus an adjustment that depends on the new expenditure share on the $$J$$ old goods. The value of $$s_{J,t+1} < 1$$, so $$\ln s_{J,t+1} < 0$$, so this term is subtracting from the growth of the price index, meaning it is making things feel cheaper.

To see how this works with affordability, let's go back and think about how this works with real growth in welfare,

$$
g_W = g_{PY} - g_P
$$

and we get

$$
g_W = (g_{PY} - g_{P}^J) - \frac{1}{\sigma-1} \ln s_{J,t+1}.
$$

The first term in parentheses is the affordability growth of the $$J$$ existing products, as usual. If $$g_{PY} > g_{P}^J$$, existing things got more affordable. That will be affected by pass-through, as explained above. The second term here is the adjustment to coming from variety. Notice that this $$g_W$$ is the growth rate of welfare, and it looks a lot like the growth rate of real GDP, but it may or may not be equal to that. We'll get back that in a minute.

With $$s_{J,t+1} < 1$$, meaning we buy some of the new varieties, the log is negative and this second term is positive, so it *adds* to growth in welfare. Think about why that is. We bought the new varieties, and in doing so shifted expenditure away from existing varieties. We must prefer the situation with the new varieties to just the old ones, because we could have just ignored the new ones. It has to be that the real value of what we purchased, to us, went up. As the value of $$s_{J,t+1}$$ gets closer and closer to zero, it means that we spent more and more on the new good. If you take a fraction close to zero, the log value of it blows up towards negative infinity, meaning the more we spend on the new variety, the bigger the gain to welfare growth.

How about $$\sigma$$? This governs how sensitive we are to things. As usual with CES, this has to be bigger than one to make sense, which just means we can't think about strict complements. That's the limit of this structure. Regardless, the closer $$\sigma$$ gets to one, the bigger the coefficient on the $$\ln s_{J,t+1}$$ term. So the less willing we are to substitute, the more powerful the impact of any given new variety. That's where Marshall's Second Law comes in, because as explained in Chapter 5, as we get richer we get more interested in variety and less willing to substitue. The value of $$\sigma$$ in Feenstra's structure goes down as we get richer. That means the size of $$g_W$$ depends more and more on variety. At the same time, lower pass-through means $$g_{P}^J$$ is less and less sensitive to changes in marginal cost and productivity, so there is less growth coming from affordability growth in existing products. That's the logic behind the claim that productivity matters less and scale matters more when we get rich.

There is of course a problem with this assessment, which is that the measured rate of economic growth by statistical agencies does not necessarily capture this full effect. In other words, the rate of real GDP growth, $$g_Y$$, may not be equal to $$g_W$$, because those agencies do not have a perfect way to account for the introduction of new varieties. They are, in general, *only* accounting for the term $$g_{PY} - g_{P}^J$$, the change in existing goods. They do not explicitly allow for entry of new varieties or exit of old ones, and this is a known issue with measuring GDP growth. See [Aghion et al. (2019)](#ref-abbkl2019) for an exposition of the impact of this on GDP growth. They find that accounting for new varieties would have raised measured growth by about one-half of a percentage point, but that this did not get demonstrably worse after 2005, meaning by itself this was not an explanation for slower growth in rich countries. This is related to a long-running debate about varieties and quality changes and whether they are captured in national statistics ([Boskin et al., 1996](#ref-boskin)), and “outlet bias”. If a new outlet sells the same products at a lower price the agencies will not pick up on this as they do not find the lowest price but use a set of what they consider representative outlets.

It doesn't mean new varieties don't matter for the actual meaured growth rate $$g_Y$$, it just is indirect. Agencies do adapt to the presence of new varieties over time, adding them into the mix, and by looking backwards to find reference prices for new varieties by using old products, an imperfect solution. But in addition, all the pro-competitive and reallocation effects work by changing the actual $$g_{PY} - g_{P}^J$$ terms. [Baqaee, Farhi, and Sangani (2024)](#ref-bfs2023) provide a full theoretical treatment of the distinction between welfare growth and GDP growth accounting for varieties. The pro-competitive and reallocation effects are adjusting the pass-through, $$\rho_j$$, and expenditure shares $$s_j$$ on the existing products, as explained above, meaning it increases affordability growth of those existing products. So the new varieties show up in growth that way immediately, even if they do not show up in their full force as in the change in welfare.

You can see from the last equation above that the distinction between $$g_W$$ and the $$g_{PY} - g_{P}^J$$ gets bigger as $$\sigma$$ goes towards one. As Marshall's Second Law pushes people to be less substitutable between products, it has opened up a bigger gap between measured GDP growth and welfare. Remember, variety growth depends on scale, so what all this is saying is that as pass-through goes down, scale and the indirect effects are all that is left to drive GDP growth, while real welfare growth depends more and more on scale as the term involving $$\ln s_{J,t+1}$$ gets more important. Once countries get rich scale is what drives the progress of living standards.

## References

<ul class="prosperity-references">
  <li id="ref-aghionhowitt1992">Aghion, Philippe and Peter Howitt (1992). "A Model of Growth through Creative Destruction." <em>Econometrica</em> 60(2), pp. 323– 351. <a href="https://ideas.repec.org/a/ecm/emetrp/v60y1992i2p323-51.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ecm/emetrp/v60y1992i2p323-51.html</a></li>
  <li id="ref-abbkl2019">Aghion, Philippe, Antonin Bergeaud, Timo Boppart, Peter J. Klenow, and Huiyu Li (2019). "Missing Growth from Creative Destruction." <em>American Economic Review</em> 109(8), pp. 2795– 2822. <a href="https://ideas.repec.org/a/aea/aecrev/v109y2019i8p2795-2822.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v109y2019i8p2795-2822.html</a></li>
  <li id="ref-bfshortnote">Baqaee, David Rezza and Emmanuel Farhi (2019). "A Short Note on Aggregating Productivity." <a href="https://ideas.repec.org/p/nbr/nberwo/25688.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/25688.html</a></li>
  <li id="ref-bf2020">Baqaee, David Rezza and Emmanuel Farhi (2020). "Productivity and Misallocation in General Equilibrium." <em>The Quarterly Journal of Economics</em> 135(1), pp. 105– 163. <a href="https://ideas.repec.org/a/oup/qjecon/v135y2020i1p105-163..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v135y2020i1p105-163..html</a></li>
  <li id="ref-br2023">Baqaee, David Rezza and Elisa Rubbo (2023). "Micro Propagation and Macro Aggregation." <em>Annual Review of Economics</em> 15(1), pp. 91– 123. <a href="https://ideas.repec.org/a/anr/reveco/v15y2023p91-123.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/anr/reveco/v15y2023p91-123.html</a></li>
  <li id="ref-bfs2023">Baqaee, David Rezza, Emmanuel Farhi, and Kunal Sangani (2024). "The Darwinian Returns to Scale." <em>The Review of Economic Studies</em> 91(3), pp. 1373– 1405. <a href="https://doi.org/10.1093/restud/rdad061" target="_blank" rel="noopener noreferrer">https://doi.org/10.1093/restud/rdad061</a></li>
  <li id="ref-boskin">Boskin, Michael J., Ellen R. Dulberger, Robert J. Gordon, Zvi Griliches, and Dale W. Jorgenson (1996). "Final Report of the Advisory Commission to Study the Consumer Price Index."</li>
  <li id="ref-dmms2025">Döpper, Hendrik, Alexander MacKay, Nathan H. Miller, and Joel Stiebale (2025). "Rising Markups and the Role of Consumer Preferences." <em>Journal of Political Economy</em> 133(8), pp. 2462– 2505. <a href="https://ideas.repec.org/a/ucp/jpolec/doi10.1086-735510.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ucp/jpolec/doi10.1086-735510.html</a></li>
  <li id="ref-feenstra1994">Feenstra, Robert C (1994). "New Product Varieties and the Measurement of International Prices." <em>American Economic Review</em> 84(1), pp. 157– 177. <a href="https://ideas.repec.org/a/aea/aecrev/v84y1994i1p157-77.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v84y1994i1p157-77.html</a></li>
  <li id="ref-krugman1979">Krugman, Paul R. (1979). "Increasing returns, monopolistic competition, and international trade." <em>Journal of International Economics</em> 9(4), pp. 469– 479. <a href="https://www.sciencedirect.com/science/article/pii/0022199679900175" target="_blank" rel="noopener noreferrer">https://www.sciencedirect.com/science/article/pii/0022199679900175</a></li>
  <li id="ref-romer1986">Romer, Paul M. (1986). "Increasing Returns and Long-Run Growth." <em>Journal of Political Economy</em> 94(5), pp. pp. 1002– 1037. <a href="http://www.jstor.org/stable/1833190" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1833190</a></li>
</ul>
