---
title: "Chapter 15: Economic limits to unlimited computing"
chapter: 15
slug: 15-technology
---

The core task-based model goes back to [Zeira (1998)](#ref-zeira1998), and this has been used in a variety of settings. Daron Acemoglu and Pascual Restrepo have several papers using this as a baseline to study the effects of automation. Key citations here are [Acemoglu and Restrepo (2018)](#ref-ar2018) for a thorough model, and [Acemoglu and Restrepo (2019)](#ref-ar2019), [Acemoglu and Restrepo (2018)](#ref-ar2018chapter), and [Restrepo (2024)](#ref-restrepo2024) for less mathematical discussions of the same concepts. The model in [Aghion, Jones, and Jones (2018)](#ref-ajj2018) is of the same kind of structure, only allowing for tasks to be imperfect substitutes or even complements. [Peretto and Seater (2013)](#ref-ps2013) have an earlier and parallel structure for “factor-eliminating technical change” which differs in terminology but for all intents and purposes expresses the same ideas.

## Automation and growth

We can understand their models in the terms used throughout the book. GDP growth in terms of affordability from ([A.6](/prosperity/03-accounting/#eq-gy-affordability)) said

$$
g_Y = \sum_{j \in J} s_j (g_{PY} - g_{pj}).
$$

For simplicity just set $$g_{PY} = 0$$, which isn't important here because it just says we are just measuring everything relative to nominal GDP.

$$
g_Y = - \sum_{j \in J} s_j g_{pj},
$$

and notice the negative sign out front just means that GDP grows when the price of the $$J$$ products goes down. In the models above, the notion of what the $$J$$ products are is tasks, rather than products *per se*. That's just a question of interpretation and doesn't change anything material. If you'd prefer to think of the $$J$$ products each being made up of a series of individual tasks, that works just as well.

([A.17](/prosperity/04-marshall/#eq-passthrough)) told us that when the marginal cost of product (or task) $$j$$ goes down, only a fraction $$\rho_j$$ of that gets passed through to the price, so $$g_{pj} = \rho_j g_{mj}$$, where $$g_{mj}$$ is the growth of marginal cost. Thus GDP growth is

$$
g_Y = - \sum_{j \in J} s_j \rho_j g_{mj}.
$$

Note that if marginal cost goes down, $$g_{mj}<0$$, and this cancels the negative sign out front and $$g_Y >0$$.

This understanding of economic growth gives us a good way of understanding how the models of AI and automation have to work. The core idea in these models is that automation generates $$g_{mj} < 0$$ by substituting capital (physical capital in the form of a robot or server farm, intangible capital in the form of the software running that robot or AI chatbot) for labor. The models simplify things by assuming that automation is all or nothing, meaning the product or task $$j$$ is produced either entirely by capital or entirely by labor.

There are thus three things we need to consider when thinking about the effects of automation. First, how much did marginal cost go down, meaning what's the size of $$g_{mj}$$? An expansion in technology like AI changes the distribution of costs between using capital and using labor for a task or product, so that a new set of them have $$g_{mj}<0$$ and firms automate those new tasks again until they reach the task or product where $$g_{mj}=0$$. In that sense the question about marginal costs is how many tasks are automated and what is the distributino of $$g_{mj}$$ values? The comment I made in the chapter is that we do not know the answer to that question.

Second, given those changes, how much of them get passed through via $$\rho_j$$? Given the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) we know via the pass-through effect ([A.18](/prosperity/04-marshall/#eq-passthrough-effect)) that $$\rho_j$$ goes down as products get cheaper, so the pass-through rate is lower in rich countries in general. Whether it is low for the particular product that is automated is another question we do not know the answer to. But note that because automation lowers the marginal cost of a given product $$j$$, any further automation (say of additional tasks involved in the product) will mean the passthrough is lower. Automation lowers the impact of further automation.

Third are the shares, $$s_j$$, which is what [Aghion, Jones, and Jones (2018)](#ref-ajj2018) examined more carefully. We know the response of these shares depends on the price sensitivity of consumers, and from expenditure effects ([A.13](/prosperity/04-marshall/#eq-expend-effect)) we know that $$s_j$$ will get less responsive to changes in the price and may in fact go *down* as the price falls from automation. If we think of the $$J$$ products as big categories of consumption that depend on tasks that get automated, we know from Chapter 5 that expenditure shares will fall on the categories that get automated, meaning they get less relevant to growth.

What [Acemoglu and Restrepo (2019)](#ref-ar2019) refer to as the “reinstatement effect” refers to the idea that in response to automation firms may take advantage of the freed-up labor to add new tasks or products. If we think of $$J$$ as big consumption categories, then this kind of task addition would happen within the category and would influence $$g_{pj}$$. If you think of $$J$$ as the tasks themselves, then you could just think of $$J$$ getting bigger, and then the relevant question is how $$s_j$$ responds to these new tasks. If they are imperfect substitutes (or complements) for existing tasks then they will have positive $$s_j$$ and all the existing task $$s_j$$ will fall. That is, adding new tasks for labor in response to automation will further lower the expenditure done on the automated tasks, limiting their impact on growth.

## AI and innovation

The original models of endogenous growth said that the change in the number of innovations or ideas, $$I$$, depended on the number of people, $$L$$, which you could think of as the entire population, just the working age population, or even as some subset of workers engaged in specific R&D activities. The canonical papers here would be [Romer (1986)](#ref-romer1986) and [Romer (1990)](#ref-romer1990) and [Aghion and Howitt (1992)](#ref-aghionhowitt1992), but there is a whole set of works here that contribute to the development of growth theory. You can find many of these early references in [Jones (1995)](#ref-jones1995) and [Jones (1997)](#ref-jones1997) where he first develops the ideas in semi-endogenous growth.

To see the what these models imply, let the number of new innovations, $$dI$$, the change in the stock of ideas, be determined as a function of both the number of people, $$L$$, and the current stock of ideas,

$$
dI = \theta L \times I^{\phi},
$$

where $$\theta$$ is some constant that scales a number of people into a number of new ideas. $$\phi$$ here tells us the impact of the current set of innovations on $$dI$$. If $$\phi>0$$ then having more innovations means $$dI$$ is higher, and as we innovate more we can generate more ideas. If $$\phi<0$$ innovation is getting harder as we pick the low-hanging fruit.

The growth rate of innovation is

$$
g_I = \theta \frac{L}{I^{1-\phi}}
$$

where $$g_I = dI/I$$. What Jones noted was that in the original models the assumption was that $$\phi=1$$, so that the growth rate of innovation increased in $$L$$, and that was it. If $$L$$ got higher, so did $$g_I$$, and that didn't track to the available data.

He noted that so long as $$\phi<1$$, the above equation implied that even as $$L$$ increased $$g_I$$, additional innovation $$I$$ *lowered* $$g_I$$. That was true even if $$0<\phi<1$$, or innovation got easier as we did more innovation, just not too easy. If $$L$$ grew, $$g_I$$ was higher, but then $$I$$ was higher, which pushed down $$g_I$$. As Jones worked out, this back and forth settled down into a constant growth rate for innovation of

$$
g_I = \frac{1}{1-\phi}g_L
$$

or the growth rate of innovation depended on the growth rate of population (or researchers, or brains). Alternatively, you can use the relationship to say that given this growth rate of innovation it will be that

$$
I = \left(\frac{\theta L}{g_I} \right)^{1/(1-\phi)}
$$

or that the level of innovation depends on the size of the population. In that sense there is a scale effect in the economy, but it makes the level of innovation depend on $$L$$, not the growth rate of innovation.

The role of AI in this setting is to add “brains”. I think this is easiest to see as a substantial increase in the rate $$g_L$$, where now $$L$$ refers to all the people and AI entities innovating, not just people. With a very high $$g_L$$ the growth rate of innovation will be high in the long run, but it will still be the case that the level of innovation is tied to the size of $$L$$.

My comment about not taking this seriously comes from noting that this setup presumes that $$I$$ is at once measurable and that all additional innovations are identical. That is, more $$L$$ means more $$I$$ in some sensible way, which is a bit hard to map to the actual sense of what an “innovation” is. That is something of an interpretation issue. The real problem is with how $$I$$ connects to GDP per capita. The basic semi-endogenous model (and the original models) presumed that GDP per capita was proportional to the number of innovations, as in

$$
y \approx I
$$

which would come about if each innovation made a product or products more affordable in some regular and predictable way. That leads to

$$
g_y \approx g_I = \frac{1}{1-\phi}g_L
$$

and in this case if AI accelerates $$g_L$$ then it translates into an acceleration of $$g_y$$.

However, as mentioned in the chapter we can break that linear relationship of $$y$$ and $$I$$, perhaps because of the spending behavior documented in rich countries or some other friction that makes it harder to implement new innovations into an existing economy. Regardless, if all we do is assume that

$$
y \approx \ln I
$$

then

$$
g_y \approx \frac{g_I}{\ln I} = \frac{1}{1-\phi}\frac{g_L}{\ln I}
$$

which declines with the size of $$I$$ regardless of the size of $$g_L$$. If the translation of innovation to GDP per capita does not keep up, then the growth rate necessarily slows down over time. This finding is not particular to choosing $$y \approx \ln I$$, and any relationship that allowed for a diminishing contribution of $$I$$ would give this result.

The additive growth evidence is from [Philippon (2022)](#ref-phil2022), and [Jones, López-Salido, and Philippon (2026)](#ref-jlp2026) adds additional evidence supporting this as a good description of how GDP per capita and total factor productivity grow over time. The Anthropic report on scenarios for AI led growth is from [Korinek et al. (2026)](#ref-kjscm2026).

## References

<ul class="prosperity-references">
  <li id="ref-ar2018chapter">Acemoglu, Daron and Pascual Restrepo (2018). "Artificial Intelligence, Automation, and Work." In <em>The Economics of Artificial Intelligence: An Agenda</em>, pp. 197– 236. National Bureau of Economic Research, Inc. <a href="https://ideas.repec.org/h/nbr/nberch/14027.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/nbr/nberch/14027.html</a></li>
  <li id="ref-ar2018">Acemoglu, Daron and Pascual Restrepo (2018). "The Race between Man and Machine: Implications of Technology for Growth, Factor Shares, and Employment." <em>American Economic Review</em> 108(6), pp. 1488– 1542. <a href="https://ideas.repec.org/a/aea/aecrev/v108y2018i6p1488-1542.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v108y2018i6p1488-1542.html</a></li>
  <li id="ref-ar2019">Acemoglu, Daron and Pascual Restrepo (2019). "Automation and New Tasks: How Technology Displaces and Reinstates Labor." <em>Journal of Economic Perspectives</em> 33(2), pp. 3– 30. <a href="https://ideas.repec.org/a/aea/jecper/v33y2019i2p3-30.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/jecper/v33y2019i2p3-30.html</a></li>
  <li id="ref-aghionhowitt1992">Aghion, Philippe and Peter Howitt (1992). "A Model of Growth through Creative Destruction." <em>Econometrica</em> 60(2), pp. 323– 351. <a href="https://ideas.repec.org/a/ecm/emetrp/v60y1992i2p323-51.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ecm/emetrp/v60y1992i2p323-51.html</a></li>
  <li id="ref-ajj2018">Aghion, Philippe, Benjamin F. Jones, and Charles I. Jones (2018). "Artificial Intelligence and Economic Growth." In <em>The Economics of Artificial Intelligence: An Agenda</em>, pp. 237– 282. National Bureau of Economic Research, Inc. <a href="https://ideas.repec.org/h/nbr/nberch/14015.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/nbr/nberch/14015.html</a></li>
  <li id="ref-jones1995">Jones, Charles I. (1995). "R&amp;D-Based Models of Economics Growth." <em>Journal of Political Economy</em> 103, pp. 759– 784.</li>
  <li id="ref-jones1997">Jones, Charles I. (1997). "Convergence Revisited." <em>Journal of Economic Growth</em> 2(2), pp. 131– 153. <a href="https://ideas.repec.org/a/kap/jecgro/v2y1997i2p131-53.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/kap/jecgro/v2y1997i2p131-53.html</a></li>
  <li id="ref-jlp2026">Jones, Callum J., David López-Salido, and Thomas Philippon (2026). "Is Growth Additive?." <a href="https://ideas.repec.org/p/nbr/nberwo/35415.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/35415.html</a></li>
  <li id="ref-kjscm2026">Korinek, Anton, Charles I. Jones, Szymon Sacher, Tess Cotter, and Peter McCrory (2026). "Economic Scenarios for Transformative AI." The Anthropic Institute Working Paper No. 2026-02.</li>
  <li id="ref-ps2013">Peretto, Pietro F. and John J. Seater (2013). "Factor-eliminating technical change." <em>Journal of Monetary Economics</em> 60(4), pp. 459– 473. <a href="https://ideas.repec.org/a/eee/moneco/v60y2013i4p459-473.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/eee/moneco/v60y2013i4p459-473.html</a></li>
  <li id="ref-phil2022">Philippon, Thomas (2022). "Additive Growth." <a href="https://ideas.repec.org/p/nbr/nberwo/29950.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/29950.html</a></li>
  <li id="ref-restrepo2024">Restrepo, Pascual (2024). "Automation: Theory, Evidence, and Outlook." <em>Annual Review of Economics</em> 16(1), pp. 1– 25. <a href="https://ideas.repec.org/a/anr/reveco/v16y2024p1-25.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/anr/reveco/v16y2024p1-25.html</a></li>
  <li id="ref-romer1986">Romer, Paul M. (1986). "Increasing Returns and Long-Run Growth." <em>Journal of Political Economy</em> 94(5), pp. pp. 1002– 1037. <a href="http://www.jstor.org/stable/1833190" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1833190</a></li>
  <li id="ref-romer1990">Romer, Paul M. (1990). "Endogenous Technological Change." <em>Journal of Political Economy</em> 98(5), pp. pp. S71– S102. <a href="http://www.jstor.org/stable/2937632" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/2937632</a></li>
  <li id="ref-zeira1998">Zeira, Joseph (1998). "Workers, Machines, and Economic Growth." <em>The Quarterly Journal of Economics</em> 113(4), pp. 1091– 1117. <a href="https://ideas.repec.org/a/oup/qjecon/v113y1998i4p1091-1117..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v113y1998i4p1091-1117..html</a></li>
</ul>
