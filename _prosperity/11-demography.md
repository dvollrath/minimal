---
title: "Chapter 11: Demographic drags"
chapter: 11
slug: 11-demography
---

Data on the working age population comes from the OECD Data Explorer section on Historical Population Data and Projected Population Data, which goes out to 2061 ([Organization for Economic Co-operation and Development, 2025](#ref-oecd)). The working age population is the number of people aged 20-64, inclusive. The working age population ratio is that divided by the total population. I use this definition of working age population because these age categories have the widest coverage in the OECD database. An alternative definition of working age population would be age 15 to 64, and the trends using this look similar. The information on economic growth rates is from [Feenstra, Inklaar, and Timmer (2015)](#ref-pwt) and the growth rates are calculated as described in the [chapter notes 3](/prosperity/03-accounting/).

Cravino, Levchenko, and Rojas document expenditure differences on goods and services by age using data from the Consumer Expenditure Survey in the United States ([Cravino, Levchenko, and Rojas (2022)](#ref-clr2022)). I think the logic of this straightforward and explained in the main text.

The age structure of firms and the relationship to population demographics is from Hopenhayn, Neira, and Singhania ([Hopenhayn, Neira, and Singhania (2022)](#ref-hns2022)). The logic here is straightforward. If $$F$$ is the number of firms and $$L$$ is the number of workers, then average firms size is $$f = L/F$$. The growth rate of average firm size is then

$$
g_f = g_L - g_F. \tag{A.29}
$$

The growth rate of the number of firms is the difference between an entry rate, $$g_{Entry}$$ and an exit rate, $$g_{Exit}$$ so that $$g_F = g_{Entry} - g_{Exit}$$. This leaves us with

$$
g_f = g_L - g_{Entry} + g_{Exit}. \tag{A.30}
$$

You can re-arrange this to be

$$
g_{Entry} = g_L + g_{Exit} - g_f \tag{A.31}
$$

or the entry rate of firms mechanically depends on three components. If the growth rate of the number of workers is high, then firm entry has to be high to keep up, all else equal. If firms exit quickly then firms have to enter quickly in order to replace them, again, all else equal. And if firm size is going up then the entrance of firms has to go *down* so that the existing firms can absorb the workers, all else equal.

Hopenhayn, Neira, and Singhania note that firm exit rates and firm size growth are consistent over time, in part because they tend to solely be a function of firm age. That is, the exit rate and growth rate of firm size do not depend themselves on firm entry rates. Once a firm is set up there is kind of a known trajectory to size and exit. This is not dissimilar to how death rates for people are not dependent on birth rates, in the sense that your chance of dying next year is not influenced (not in any important way) by the number of babies born next year.

Once $$g_f$$ and $$g_{Exit}$$ are pinned down, then this means that the firm entry rate moves in direct response to the growth rate of the number of workers. When $$g_L$$ dropped in rich countries, so did firm entry.

The implication for the age structure of firms from this follows directly. If fewer “baby” firms are entering the market at age zero, and the “death rate” of firms - exit - is not changing, then the average firm is getting older. Thus the aging of the workforce leads directly to an aging of the firm structure. Note that this also leads to, on average, larger firms. That's not because $$g_f$$ changed - firms get bigger at the same rate as before - but it is a compositional change. There are just fewer young, small firms.

Last, the changing data on fertility, education, and workforce participation is from Doepke, Hannusch, Kindermann, and Tertilt ([Doepke et al. (2023)](#ref-dhkt2023)). Kearney and Levine review both reasons for the fertility decline and a raft of evidence on policies that influence fertility rate ([Kearney and Levine (2025)](#ref-kl2025)).

On immigration, [Peters (2022)](#ref-peters2022) looks at outcomes in West Germany following the forced immigration of native Germans from Eastern Europe. [Sequeira, Nunn, and Qian (2020)](#ref-snq2020) look at the long-run consequences of the age of mass migration to the United States. They do not have a strict experiment to use, but take advantage of differences across counties in their access to transportation networks to distinguish those where migration was relatively cheap to where it was relatively expensive. Places that had the advantage of being cheap to migrate to got more migrants, naturally, and then experienced better long-run outcomes. They account for and control for the direct effect of better transport in the design. [Hunt and Gauthier-Loiselle (2010)](#ref-hgl2010) look specifically at patent activity and find that higher immigrant shares raise overall patent rates. The H1-B study is from [Abramitzky et al. (2026)](#ref-NBERw35560).

[Fairlie and Lofstrom (2015)](#ref-fl2015) review evidence on immigration and entrepreneurship. Sari Pekkala Kerr and William Kerr have collaborated on a number of pieces that provide evidence on immigrants greater rate of entrepreneurship and innovation. Those include [Pekkala Kerr and Kerr (2020)](#ref-kk2020), [Kerr et al. (2017)](#ref-kkop2017), and [Kerr and Kerr (2016)](#ref-kk2016).

## References

<ul class="prosperity-references">
  <li id="ref-NBERw35560">Abramitzky, Ran, Leah Platt Boustan, Ahmet Gulek, and Jens Hainmueller (2026). "Long-Run Effects of H-1B Immigration on the U.S. Economy." <a href="http://www.nber.org/papers/w35560" target="_blank" rel="noopener noreferrer">http://www.nber.org/papers/w35560</a></li>
  <li id="ref-clr2022">Cravino, Javier, Andrei Levchenko, and Marco Rojas (2022). "Population Aging and Structural Transformation." <em>American Economic Journal: Macroeconomics</em> 14(4), pp. 479– 98. <a href="https://www.aeaweb.org/articles?id=10.1257/mac.20200371" target="_blank" rel="noopener noreferrer">https://www.aeaweb.org/articles?id=10.1257/mac.20200371</a></li>
  <li id="ref-dhkt2023">Doepke, Matthias, Anne Hannusch, Fabian Kindermann, and Michèle Tertilt (2023). "The economics of fertility: a new era." In Lundberg, Shelly and Alessandra Voena (eds.), <em>Handbook of the Economics of the Family</em>, pp. 151– 254. North-Holland. <a href="https://www.sciencedirect.com/science/article/pii/S2949835X23000034" target="_blank" rel="noopener noreferrer">https://www.sciencedirect.com/science/article/pii/S2949835X23000034</a></li>
  <li id="ref-fl2015">Fairlie, Robert W. and Magnus Lofstrom (2015). "Immigration and Entrepreneurship." In Chiswick, Barry R. and Paul W. Miller (eds.), <em>Handbook of the Economics of International Migration</em>, pp. 877– 911. North-Holland. <a href="https://www.sciencedirect.com/science/article/pii/B9780444537683000175" target="_blank" rel="noopener noreferrer">https://www.sciencedirect.com/science/article/pii/B9780444537683000175</a></li>
  <li id="ref-pwt">Feenstra, Robert C., Robert Inklaar, and Marcel P. Timmer (2015). "The Next Generation of the Penn World Table." <em>American Economic Review</em> 105(10), pp. 3150– 82. <a href="https://www.aeaweb.org/articles?id=10.1257/aer.20130954" target="_blank" rel="noopener noreferrer">https://www.aeaweb.org/articles?id=10.1257/aer.20130954</a></li>
  <li id="ref-hns2022">Hopenhayn, Hugo, Julian Neira, and Rish Singhania (2022). "From Population Growth to Firm Demographics: Implications for Concentration, Entrepreneurship and the Labor Share." <em>Econometrica</em> 90(4), pp. 1879– 1914. <a href="https://doi.org/10.3982/ECTA18012" target="_blank" rel="noopener noreferrer">https://doi.org/10.3982/ECTA18012</a></li>
  <li id="ref-hgl2010">Hunt, Jennifer and Marjolaine Gauthier-Loiselle (2010). "How Much Does Immigration Boost Innovation?." <em>American Economic Journal: Macroeconomics</em> 2(2), pp. 31– 56. <a href="https://ideas.repec.org/a/aea/aejmac/v2y2010i2p31-56.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aejmac/v2y2010i2p31-56.html</a></li>
  <li id="ref-kl2025">Kearney, Melissa Schettini and Phillip B. Levine (2025). "Why Is Fertility So Low in High Income Countries?." <a href="https://ideas.repec.org/p/nbr/nberwo/33989.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/33989.html</a></li>
  <li id="ref-kk2016">Kerr, Sari Pekkala and William R. Kerr (2016). "Immigrant Entrepreneurship." In <em>Measuring Entrepreneurial Businesses: Current Knowledge and Challenges</em>, pp. 187– 249. National Bureau of Economic Research, Inc. <a href="https://ideas.repec.org/h/nbr/nberch/13502.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/nbr/nberch/13502.html</a></li>
  <li id="ref-kkop2017">Kerr, Sari Pekkala, William Kerr, Çaǧlar Özden, and Christopher Parsons (2017). "High-Skilled Migration and Agglomeration." <em>Annual Review of Economics</em> 9(1), pp. 201– 234. <a href="https://ideas.repec.org/a/anr/reveco/v9y2017p201-234.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/anr/reveco/v9y2017p201-234.html</a></li>
  <li id="ref-oecd">Organization for Economic Co-operation and Development (2025). "OECD Data Explorer." <a href="https://data-explorer.oecd.org/" target="_blank" rel="noopener noreferrer">https://data-explorer.oecd.org/</a></li>
  <li id="ref-kk2020">Pekkala Kerr, Sari and William Kerr (2020). "Immigrant entrepreneurship in America: Evidence from the survey of business owners 2007 &amp; 2012." <em>Research Policy</em> 49(3). <a href="https://ideas.repec.org/a/eee/respol/v49y2020i3s0048733319302367.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/eee/respol/v49y2020i3s0048733319302367.html</a></li>
  <li id="ref-peters2022">Peters, Michael (2022). "Market Size and Spatial Growth: Evidence From Germany&#x27;s Post-War Population Expulsions." <em>Econometrica</em> 90(5), pp. 2357– 2396. <a href="https://ideas.repec.org/a/wly/emetrp/v90y2022i5p2357-2396.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/wly/emetrp/v90y2022i5p2357-2396.html</a></li>
  <li id="ref-snq2020">Sequeira, Sandra, Nathan Nunn, and Nancy Qian (2020). "Immigrants and the Making of America." <em>The Review of Economic Studies</em> 87(1), pp. 382– 419. <a href="https://ideas.repec.org/a/oup/restud/v87y2020i1p382-419..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/restud/v87y2020i1p382-419..html</a></li>
</ul>
