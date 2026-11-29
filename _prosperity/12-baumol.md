---
title: "Chapter 12: The cost disease of time, people, and place"
chapter: 12
slug: 12-baumol
---

The residual affordability growth terms in Figure 12.2 are based on the same $$g_{Afford,j}$$ terms calculated for industry $$j$$ (in country $$i$$ at year $$t$$) described in prior chapter notes. As mentioned in the text I want to pull out systematic differences in country, year, and country/year to look just at the underlying differences. To do that I use a simple regression

$$
g_{Afford,ijt} = \alpha + \beta_i + \gamma_t + \delta_{it} + \epsilon_{ijt}
$$

that includes fixed effects for country ($$\beta_i$$), year ($$\gamma_t$$), and country/year ($$\delta_{it}$$). That re-centers all the data around zero, and the average of those FE's are all added back to the observations so that they still hit the overall averages. In particular, the fitted values are

$$
\hat{g}_{Afford,ijt} = \hat{\alpha} + \overline{\hat{\beta}_i} + \overline{\hat{\gamma}_t} + \overline{\hat{\delta}_{it}}.
$$

The trends in industry shares in the final two figures are, I think, somewhat self-explanatory. They are binned plots, but there are no fixed effects removed. They just show the average values of these shares across countries. The industry definitions are the broader OECD ones.

The origins of Baumol's work on the cost disease of services and unbalanced growth goes back to [Baumol and Bowen (1965)](#ref-baumolbowen65) and [Baumol (1967)](#ref-baumol67). The later work on the distinction in services is from [Baumol, Blackman, and Wolff (1985)](#ref-bbw1985) and [Duarte and Restuccia (2020)](#ref-duarterest2020). I use this selection from Baumol's 1967 paper all the time, including in an earlier book, but it is just too good not to use again.

> The basic source of differentiation resides in the role played by labor in the activity. In some cases labor is primarily an instrument - an incidental requisite for the attainment of the final product, while in other fields of endeavor, for all practical purposes the labor is itself the end product. Manufacturing encompasses the most obvious examples of the former type of activity. When someone purchases an air conditioner he neither knows nor cares how much labor went into it. He is not concerned one way or the other with an innovation that reduces the manpower requirements for the production of his purchase by 10 per cent if the price and the quality of the product are unaffected. Thus it has been possible, as it were, behind the scenes, to effect successive and cumulative decreases in the labor input coefficient for most manufactured goods, often along with some degree of improvement in the quality of the product.
>
> On the other hand there are a number of services in which the labor is an end in itself, in which quality is judged directly in terms of amount of labor. Teaching is a clear-cut example, where class size (number of teaching hours expended per student) is often taken as a critical index of quality. Here, despite the invention of teaching machines and the use of closed circuit television and a variety of other innovations, there still seem to be fairly firm limits to class size. We are deeply concerned when elementary school classes grow to 50 pupils and are disquieted by the idea of college lectures attended by 2000 underclassmen. Without a complete revolution in our approach to teaching there is no prospect that we can ever go beyond these levels (or even up to them) with any degree of equanimity. An even more extreme example is one I have offered in another context: live performance. A half hour horn quintet calls for the expenditure of 2 man-hours in its performance, and any attempt to increase productivity here is likely to be viewed with concern by critics and audience alike

As seen in the chapter, the real distinction I make from Baumol is in extending this idea to that use of space.

## References

<ul class="prosperity-references">
  <li id="ref-baumolbowen65">Baumol, W. J. and W. G. Bowen (1965). "On the Performing Arts: The Anatomy of Their Economic Problems." <em>The American Economic Review</em> 55(1/2), pp. 495– 502. <a href="http://www.jstor.org/stable/1816292" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1816292</a></li>
  <li id="ref-baumol67">Baumol, William J. (1967). "Macroeconomics of Unbalanced Growth: The Anatomy of Urban Crisis." <em>The American Economic Review</em> 57(3), pp. 415– 426. <a href="http://www.jstor.org/stable/1812111" target="_blank" rel="noopener noreferrer">http://www.jstor.org/stable/1812111</a></li>
  <li id="ref-bbw1985">Baumol, William J, Sue Anne Batey Blackman, and Edward N Wolff (1985). "Unbalanced Growth Revisited: Asymptotic Stagnancy and New Evidence." <em>American Economic Review</em> 75(4), pp. 806– 817. <a href="https://ideas.repec.org/a/aea/aecrev/v75y1985i4p806-17.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v75y1985i4p806-17.html</a></li>
  <li id="ref-duarterest2020">Duarte, Margarida and Diego Restuccia (2020). "Relative Prices and Sectoral Productivity." <em>Journal of the European Economic Association</em> 18(3), pp. 1400– 1443. <a href="https://ideas.repec.org/a/oup/jeurec/v18y2020i3p1400-1443..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/jeurec/v18y2020i3p1400-1443..html</a></li>
</ul>
