---
title: "Chapter 4: Marshall's Second Law"
chapter: 4
slug: 04-marshall
---

Before I outline the math behind Marshall's Second Law, I should comment on the name of it. Unlike Newton's Laws of Motion, there is not a generally accepted set of Marshall's laws, in part because he proposed so many of them. He certainly did not name them himself. I cannot find a clear indication of who first referred to this as Marshall's Second Law, but it became common in international economics in the last twenty years. It is sometimes referred to as Harrod's Law of Demand, as Harrod used this in his *The Trade Cycle*, ([Harrod, 1936](#ref-harrod)). I'm sticking with Marshall because I can identify the specific point at which he proposed this, and he used it first.

The specific instance of this “Law” I have in mind is from Marshall's *Principles of Economics*, which he originally published in 1890. I'm pulling this from the 8th edition, Book III, Chapter IV (The Elasticity of Wants), Section 2, published in 1920:

> The elasticity of demand is great for high prices, and great, or at least considerable, for medium prices; but it declines as the price falls; and gradually fades away if the fall goes so far that satiety level is reached.

I believe that makes sense without too much translation. He refers to satiety here as putting a limit on the elasticity, but as the math will show we don't need that to have his Law make sense.

## The math

I'll put this is mathematical terms to show what Marshall's Second Law looks like in terms of demand curves and their properties, and then use those results to show how this affects expenditures, markups, and the pass-through of costs from firms to consumers.

Let someone have Marshallian demand for a product such that the amount they consume is $$c = c(p,P,M)$$, where $$p$$ is the price of the product, and $$P$$ is the price of “everything else” they could buy. $$M$$ is the income they have to spend. Marshallian in this case means it is the solution to an optimization problem where they are maximizing their utility subject to a budget constraint. One thing we know about Marshallian demand is that it is homogenous of degree zero, meaning that if you multiply $$p$$, $$P$$, and $$M$$ by the same proportion, $$c$$ will stay the same. That means $$c(p,P,M) = c(p/M, P/M, 1)$$, or we can think of the affordability of the goods, $$p/M$$, as what matters for demand, and not the absolute price. All the properties here are about how demand changes in response to $$p$$, holding $$P$$ and $$M$$ constant. To simplify things, then, I'll just refer to $$c = c(p)$$.

We're interested in the price elasticity of demand, which is the percent change in amount consumed given a percent change in price. Let the size of the elasticity be

<a id="eq-elasticity"></a>

$$
\epsilon_c(p) = - \frac{c'(p)p}{c} > 0 \tag{A.8}
$$

where $$c'(p)<0$$ is the derivative of $$c(p)$$ with respect to $$p$$. This derivative is negative, which is just Marshall's *First* Law that demand curves slope down. By putting the negative sign in front of this I'm looking at the strength of the effect of price on consumption (as opposed to the strength meaning a bigger negative number, or going down).

Marshall's Second Law can be stated as how the elasticity itself changes with respect to price,

<a id="eq-second"></a>

$$
\epsilon^{'}_c(p) > 0, \tag{A.9}
$$

where the $$'$$ refers to the derivative of $$\epsilon$$ with respect to the argument, $$p$$. This means that the size of the elasticity of demand gets smaller when the price goes down, and vice versa. In Marshall's words, “The elasticity of demand is great for high prices .. . but it declines as the price falls”.

Evaluate this elasticity and we get $$\epsilon^{'}_c(p) = -c''(p)p/c - c'(p)/c$$ and we can plug this is to ([A.9](/prosperity/04-marshall/#eq-second)) to show that it holds when

$$
c''(p) < - \frac{c'(p)}{p}. \tag{A.10}
$$

This tells us that Marshall's Second Law is about the shape of the demand curve. Remember that $$c'(p) <0$$ so the thing on the right-hand side is some positive number. If $$c''(p)$$ is negative, then this holds automatically. A negative second derivative of the demand curve $$c(p)$$ means that it is concave to the origin. If $$c''(p) = 0$$ this holds as well, which would be the case if the demand curve was a straight line, like out of a textbook. Finally, if $$c''(p) >0$$ Marshall's Second Law might still hold if $$c''(p)$$ isn't too big. The demand curve cannot be too convex.

If $$c''(p)<0$$ then as $$p$$ goes to zero it must be that $$c(p)$$ goes to a finite number, meaning there is some kind of satiation point, as Marshall speculated about. But if $$c''(p) >0$$ (but not too big) then as $$p$$ goes to zero the value of $$c(p)$$ can still go to infinity, meaning no satiation, even though Marshall's Second Law still holds. Satiation is a good way to understand Marshall, but not necessary.

## Expenditures

In terms of expenditures, let those be

<a id="eq-expenditure"></a>

$$
e = p c(p) \tag{A.11}
$$

and we can look at the elasticity of expenditures with respect to price

<a id="eq-expend-elas"></a>

$$
\nu_e(p) = (c(p) + pc'(p))\frac{p}{e} = 1 - \epsilon_c(p). \tag{A.12}
$$

That means anything that happens with $$\epsilon_c(p)$$ impacts the reponse of expenditure to price. This also tells us that the sign of $$\nu_e(p)$$ depends on the *size* of the demand elasticity $$\epsilon_c(p)$$. If $$\epsilon_c(p) > 1$$ (consumers are price elastic) then $$\nu_e(p)<0$$ and if the price falls expenditure goes *up*. On the other hand if $$\epsilon_c(p)<1$$ (consumers are price inelastic) then $$\nu_e(p)>0$$ and if the price falls expenditure goes *down*.

You can now think about what happens to $$\nu_e(p)$$ as the price goes down. We need the derivative of this with respect to price

<a id="eq-expend-effect"></a>

$$
\frac{\partial \nu_e(p)}{\partial p} = - \epsilon_c'(p) < 0. \tag{A.13}
$$

This derivative is always negative when the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) holds. Think about what that means starting from the point where the price is high enough that $$\epsilon_c(p)$$ is “big” and $$\nu_e(p)$$ is a big *negative* number. As the price goes down $$\nu_e(p)$$ goes *up*, which means it becomes a smaller negative number. Expenditures still go up when $$p$$ goes down, but by a smaller percent. Eventually, if the price were to go down far enough we'd have $$\nu_e(p)>0$$ and then as the price goes down expenditure goes *down* further and that effect gets *stronger* as the price continues to fall.

The larger lesson here is that the expenditure response to a drop in price is biggest (and positive) when the price is big, and the expenditure response goes down as the price goes down, to the point that when the price is low enough expenditures will drop when prices do. This has big implications for firms and the economy.

## Markups and pass-through

Think of a firm that faces this customer and knows their demand curve is $$c(p)$$. Their profits are

<a id="eq-profit"></a>

$$
\pi = p c(p) - m c(p) \tag{A.14}
$$

where $$p c(p)$$ are their revenues and $$m$$ is their marginal cost, so that $$m c(p)$$ are total costs. They'll pick a price to maximize this. This looks a lot like a monopolist problem, and that's true in form. But you can easily think of $$c(p)$$ as representing the residual demand curve facing this firm after taking into account the demand going to their competitors. Only in perfect competition (immediate free entry of competitors) would the firm take the price as fixed (meaning they think $$\epsilon_c(p)$$ is close to infinity). In any other kind of setting (monopolistic competition, oligopoly, etc.) the firm has at least some pricing power, and $$c(p)$$ captures that. Even gas stations have *some* ability to determine price, if only by a penny or two, based on their location.

The solution of this problem is to charge a price over marginal cost, with the gap depending on how sensitive consumers are to change in price. You can find that by maximizing ([A.14](/prosperity/04-marshall/#eq-profit)) with respect to $$p$$. That first order condition will look like this,

$$
\frac{p-m}{p}  = - \frac{c(p)}{pc'(p)} = \frac{1}{\epsilon_c(p)}
$$

and we can re-arrange this in terms of a markup of price over marginal cost, denoted by $$\mu$$

<a id="eq-markup"></a>

$$
\mu = \frac{p}{m} = \frac{1}{1- \frac{1}{\epsilon_c(p)}}. \tag{A.15}
$$

If $$\epsilon_c(p)$$ is big, then $$\mu \rightarrow 1$$, or the firm can't charge much of a markup. Consumers are price sensitive, and if the firm raised the price a little they'd lose customers. Think of this in terms of expenditures. With people that are price sensitive, lowering the price raises expenditures and revenues, so the firm has a big incentive to lower the price close to marginal cost as they'll get a lot of extra sales out of this. But as $$\epsilon_c(p)$$ gets smaller and gets closer to one, $$\mu$$ gets bigger. The expenditure effect of lowering the price is small, so it doesn't pay to keep dropping price. Or, if you like, customers are less concerned with price, so the firm can raise them a little and still keep customers. Either way, the markup is bigger when the elasticity is lower.

An important point here is that all this only makes sense to firms if $$\epsilon_c(p)>1$$. Or, rather, firms can only make sense of a market if they operate in the range where $$\epsilon_c(p)>1$$ and hence $$\nu_e(p)<0$$, and sales are inversely related to price. We'll see data that indicate for some industries or consumer goods that $$\nu_e(p)>0$$, and that's okay, as those are big agglomerations of firms, and any firm in that industry or making that consumer good can still face $$\nu_e(p)<0$$ (they compete with other suppliers) even though overall spending for that industry or category of products goes down with price.

Note that whatever we think about the elasticity or markups, the level of the price is still keyed off of the marginal cost. So in that sense what drives the price lower over time is costs. We could then ask what happens to the markup as the marginal cost for a firm goes down when Marshall's Second Law holds. In elasticity terms

$$
\frac{\partial \mu}{\partial m}\frac{m}{\mu} = -\left(1- \frac{1}{\epsilon_c(p)}\right)^{-2}\frac{\epsilon_c'(p)}{\epsilon_c(p)^2}m = - \frac{1}{\epsilon_c(p)-1}\frac{\epsilon_c'(p)p}{\epsilon_c(p)}
$$

If the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) holds, then it follows that

<a id="eq-markup-effect"></a>

$$
\frac{\partial \mu}{\partial m}\frac{m}{\mu} < 0 \tag{A.16}
$$

and markups go up as marginal costs go down. Marshall's Second Law implies that firms with lower marginal costs will also be those that charge high markups, and looking from the other perspective it means that when we see firms with high markups it implies they have low marginal costs. Marginal costs depend on productivity, among other things, so Marshall's Second Law says that high markups are a sign of high productivity.

A related concept is pass-through, which is the elasticity of price with respect to marginal cost, or how much a change in costs gets “passed through” to consumers. Define pass-through as $$\rho$$

<a id="eq-passthrough"></a>

$$
\rho = \frac{\partial p}{\partial m}\frac{m}{p} = 1 + \frac{\partial \mu}{\partial m}\frac{m}{\mu}. \tag{A.17}
$$

If the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) holds then we know from ([A.16](/prosperity/04-marshall/#eq-markup-effect)) that the elasticity here is negative, and therefore passthrough has to be less than one,

<a id="eq-passthrough-effect"></a>

$$
\rho < 1 . \tag{A.18}
$$

For a firm facing consumers who obey Marshall's Second Law, any changes in marginal cost - good or bad - will not get fully passed on to consumers.

It's important here to note that as marginal cost (and hence the price) goes down, $$\epsilon_c(p)$$ goes down, and the elasticity of markups to marginal costs gets *bigger* in absolute size (more negative), and hence pass-through goes *down*. That means that once marginal costs are low and markups are high, any further drop in marginal cost does not get passed onto consumers but absorbed by the markup. Growth in productivity at firms that already have low marginal costs don't translate to lower prices.

## Complements and varieties

I referred to Marshall's Second Law as meaning that products become “less substitutable” or “more complementary” as countries get rich. As noted I'm abusing those terms, although the damage is perhaps not quite as bad as it seems. What defines a complement (or substitute) is not fixed. Hicks' definition of net complements as the compensated demand of good $$i$$ going down if the price of good $$j$$ goes up (with the symmetry of demand for $$j$$ with respect to the price of $$i$$) is only one possible definition. It is a textbook definition that makes sense when one is studying the Slutsky matrix and nuances of demand systems.

But when studying economic growth what we care about are expenditure changes in response to prices, which are Marshallian demand concepts. We could use the concept of “gross complements” or “gross substitutes”, but even that is not quite what we want, as we're interested in how expenditure shares respond to *own* prices, as that is what goes into the calculation of the growth rate.

Start with the standard budget constraint over $$j$$ goods

$$
\sum_j p_j c_j = M,
$$

where $$M$$ is total income, $$p_j$$ are the prices, and $$c_j$$ are the amounts chosen. Cournot aggregation says that with respect to a price change in good $$i$$,

$$
c_i + p_i \frac{\partial c_i}{\partial p_i} + \sum_{j \neq i} p_j \frac{\partial c_j}{\partial p_i} = 0
$$

which we can write in this form

<a id="eq-cournot"></a>

$$
c_i \left(1 - \epsilon_{ci}(p_i) \right) + \sum_{j \neq i} p_j \frac{\partial c_j}{\partial p_i} = 0 \tag{A.19}
$$

where $$\epsilon_{ci}(p_i) >0$$ has the definition of the strength of the price elasticity I gave above only using the subscript $$ci$$ to indicate that this is the own-price elasticity. Note that $$1 - \epsilon_{ci}(p_i)$$ is the expenditure elasticity ([A.12](/prosperity/04-marshall/#eq-expend-elas)) for good $$i$$.

If $$\epsilon_{ci}(p_i) <1$$ it will be the case that the summation term has to be negative for Cournot Aggregation to hold. That is, when a given product $$i$$ has an own-price elasticity less than one, it must be the case that *some* other product or products have Marshallian cross-price elasticities that are less than zero, $$\partial c_j /\partial p_i$$ for some set of $$j$$ products. In other words, when the own-price elasticity is less than one, good $$i$$ must have *some* gross complements in the economy. When $$\epsilon_{ci}(p_i) > 1$$ the summation term has to be positive, and the logic works in reverse. There must be some products $$j$$ that are gross substitutes for $$i$$.

The Second Law ([A.9](/prosperity/04-marshall/#eq-second)) says that $$\epsilon_{ci}(p_i)$$ goes down as the price goes down. And ([A.19](/prosperity/04-marshall/#eq-cournot)) means that some of the cross-price derivatives in the summation must get smaller (or even flip to being negative). That's the sense in which I mean that as countries get rich - prices go down - products become “less substitutable” and “more complementary”.

The intuition for thinking about quantities and varieties follows from the same logic. If spending on good $$i$$ goes up when the price of $$i$$ goes down, then people are necessarily spending less on some good $$j$$. Consumption of good $$i$$ goes up and consumption of good $$j$$ (or many of them) goes down. The person values the quantity of $$c_i$$ rather than consuming many types of goods. But given the Second Law ([A.9](/prosperity/04-marshall/#eq-second)) we know that this own price response to $$p_i$$ gets smaller and smaller as the price gets smaller, which means the “quantity” response gets weaker. If $$\epsilon_{ci}(p_i)<1$$ then people take advantage of lower $$p_i$$ to buy more of *other* products, valuing “variety”.

## Evidence

The Swiss “experiment” using the currency appreciation is from [Auer et al. (2024)](#ref-ablv2024), and the study of U.S. retail pricing is from [DellaVigna and Gentzkow (2019)](#ref-dvg2019). Using markups to infer Marshall's Second Law relies on the logic I laid out above. Evidence from the U.S. and Canadian retailers is in [Anderson, Rebelo, and Wong (2020)](#ref-arw2020). [Mayer, Melitz, and Ottaviano (2021)](#ref-mmo2021) use data from France to confirm that markups are higher on products exported to richer countries. [Arkolakis et al. (2019)](#ref-acdr2019) find a similar effect using data from the United States. [Sangani (2024)](#ref-sangani2024) provided the evidence that high-income households pay higher markups that low-income households on the same product, and that high-income households buy a different set of high-markup products than low-income housedholds. [Kaplan and Menzio (2016)](#ref-kaplanmenzio2016) find distinctions in shopping behavior through the stores that people visit, as high-income households shop at less affordable outlets, consistent with Marshall's Second Law.

[Bils and Klenow (2001)](#ref-bk2001) looked consumption growth in the U.S. and found increased reliance on variety by examining how often the BLS substituted out products within categories. [Neiman and Vavra (2023)](#ref-neimanvarvra2023) document the increase in niche consumption using product-level information from the Nielsen database that tracks individual spending.

## References

<ul class="prosperity-references">
  <li id="ref-arw2020">Anderson, Eric, Sergio Rebelo, and Arlene Wong (2020). "Markups Across Space and Time." <a href="https://ideas.repec.org/p/pri/econom/2020-6.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/pri/econom/2020-6.html</a></li>
  <li id="ref-acdr2019">Arkolakis, Costas, Arnaud Costinot, Dave Donaldson, and Andrés Rodríguez-Clare (2019). "The Elusive Pro-Competitive Effects of Trade." <em>The Review of Economic Studies</em> 86(1), pp. 46– 80. <a href="https://ideas.repec.org/a/oup/restud/v86y2019i1p46-80..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/restud/v86y2019i1p46-80..html</a></li>
  <li id="ref-ablv2024">Auer, Raphael, Ariel Burstein, Sarah Lein, and Jonathan Vogel (2024). "Unequal Expenditure Switching: Evidence from Switzerland." <em>The Review of Economic Studies</em> 91(5), pp. 2572– 2603. <a href="https://ideas.repec.org/a/oup/restud/v91y2024i5p2572-2603..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/restud/v91y2024i5p2572-2603..html</a></li>
  <li id="ref-bk2001">Bils, Mark and Peter J. Klenow (2001). "The Acceleration of Variety Growth." <em>American Economic Review</em> 91(2), pp. 274– 280. <a href="https://www.aeaweb.org/articles?id=10.1257/aer.91.2.274" target="_blank" rel="noopener noreferrer">https://www.aeaweb.org/articles?id=10.1257/aer.91.2.274</a></li>
  <li id="ref-dvg2019">DellaVigna, Stefano and Matthew Gentzkow (2019). "Uniform Pricing in U.S. Retail Chains." <em>The Quarterly Journal of Economics</em> 134(4), pp. 2011– 2084. <a href="https://ideas.repec.org/a/oup/qjecon/v134y2019i4p2011-2084..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v134y2019i4p2011-2084..html</a></li>
  <li id="ref-harrod">Harrod, Roy F. (1936). <em>The Trade Cycle</em>. Oxford: Clarendon Press.</li>
  <li id="ref-kaplanmenzio2016">Kaplan, Greg and Guido Menzio (2016). "Shopping Externalities and Self-Fulfilling Unemployment Fluctuations." <em>Journal of Political Economy</em> 124(3), pp. 771– 825. <a href="https://ideas.repec.org/a/ucp/jpolec/doi10.1086-685909.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ucp/jpolec/doi10.1086-685909.html</a></li>
  <li id="ref-marshall1890">Marshall, Alfred (1890). <em>Principles of Economics</em> (1st ed.). Macmillan.</li>
  <li id="ref-marshall1920">Marshall, Alfred (1920). <em>Principles of Economics</em> (8th ed.). Macmillan.</li>
  <li id="ref-mmo2021">Mayer, Thierry, Marc J. Melitz, and Gianmarco I. P. Ottaviano (2021). "Product Mix and Firm Productivity Responses to Trade Competition." <em>The Review of Economics and Statistics</em> 103(5), pp. 874– 891. <a href="https://ideas.repec.org/a/tpr/restat/v103y2021i5p874-891.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/tpr/restat/v103y2021i5p874-891.html</a></li>
  <li id="ref-neimanvarvra2023">Neiman, Brent and Joseph Vavra (2023). "The Rise of Niche Consumption." <em>American Economic Journal: Macroeconomics</em> 15(3), pp. 224– 264. <a href="https://ideas.repec.org/a/aea/aejmac/v15y2023i3p224-64.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aejmac/v15y2023i3p224-64.html</a></li>
  <li id="ref-sangani2024">Sangani, Kunal (2024). "Markups Across the Income Distribution: Measurement and Implications." Working paper.</li>
</ul>
