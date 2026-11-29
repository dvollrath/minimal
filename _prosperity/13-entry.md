---
title: "Chapter 13: Leveraging local markets"
chapter: 13
slug: 13-entry
---

The summary of the quantitative gains from trade is from [Costinot and Rodríguez-Clare (2014)](#ref-costinotrc2014), and the evaluation of the possible further gains from free trade is from [Caliendo et al. (2023)](#ref-cfrt2015). [Ramondo, Rodríguez-Clare, and Saborío-Rodriguez (2016)](#ref-rrcsr2016) assess the role of scale effects in models of trade and find that they imply that big countries should be much richer than small ones, and that the differences are so large as to be ludicrous. They essentially create a nested model of trade. Within a domestic economy different locations trade with one another, facing transport costs and other frictions, which limits the gains from size for big countries, and then those frictional domestic economies trade with one another. Domestic frictions solve most of the implied problem with scale (but not all).

[Walsh (2025)](#ref-walshEntry) documented the role of establishment growth across localities in the United States, and I replicated some of his basic findings in the chapter. The Business Dynamics Statistics (BDS) ([United States Census Bureau, 2025](#ref-bds)) are summary data derived from the U.S. Census Longitudinal Business Database, which contains information on sales, wages, and employment, among other things, for establishments in the United States. I use the information summarized at the level of the metropolitan statistical area (MSA), which is a Census construct that maps to large urban areas. One example of an MSA is the “Houston-Sugarland-Woodlands” area and encompasses what we would more casually refer to as “greater Houston”. Walsh uses a different construct of commuting zones, which are similar but tend to be smaller and are meant to capture the idea of areas within which workers might reasonably live and work. As per his paper, the results hold up using MSA or county-level data.

The BDS reports data on total employment and total establishments in an MSA in each year. I calculate the average size of an establishment in the obvious way for MSA $$i$$ at time $$t$$,

$$
Size_{it} = \frac{Employ_{it}}{Estab_{it}},
$$

and thus mechanically it is the case that

$$
Employ_{it} = Estab_{it} \times Size_{it}.
$$

The log difference in employment over twenty years is

$$
\ln Employ_{it} - \ln Employ_{i,t-20} = \left[\ln Estab_{it} - \ln Estab_{i,t-20}\right] + \left[\ln Size_{it} - \ln Size_{i,t-20}\right]
$$

and those log differences are what is plotted in Figure 13.1. In the figure I label the axes as percent changes, which is not precise in the case of these long differences but I did not think the point of the figure was lost with this ambiguity.

For the figure on employment creation and destruction, the annual growth rate of employment is $$\ln Employ_{it} - \ln Employ_{i,t-1}$$. The four rates are based on reported data in the BDS. In each calculationg, the $$Denom_{it}$$ is as reported by the BDS and is equal to $$Denom_{it} = 0.5\times(Emp_{it} + Emp_{i,t-1})$$. The employment growth rate for each series is the reported number of jobs created/destroyed divided by $$Denom_{it}$$ and the multiplied by 100 to put it in percent terms. For the destruction numbers I multiply by negative one as well so they are plotted as losing jobs. The four fields I use are:

- Continuing establishments that grew: `job_creation_births`
- Entering establishments: `job_creation_continuers`
- Exiting establishments: `job_destruction_deaths`
- Continuing establishments that shrunk: `job_destruction_continuers`

[Bento (2020)](#ref-bento2020) is the comparison of fixed costs of firm startup and the cost of entering a product market (which could be a location). It was motivated by theoretical results that did not match empirical results. In the empirics we tend to find that “barriers to entry” are associated with less innovation, but one problem here is that what constitutes a barrier to entry is not well specified. In practice these empirical papers tend to find that when markups are higher innovation is lower, unless markups are already at very low levels, as in [Aghion et al. (2005)](#ref-abbg2005). If one assumes that the markups are due to increased market power because of barriers to entry from competitors, then this makes sense as an interpretation.

As Bento points out, however, almost any model of innovation would predict that higher barriers to entry should increase the incentive to innovate as that means competitors cannot steal or absorb market share, a point Schumpeter had already made in the 1940s. Bento's observation was that barriers to entry to *firms* are different that barriers to entry of those firms into *product markets*. Higher barriers to entry for firms might well increase incentives to innovate by those firms, as theory expects, while higher barriers to entry of those firms to products markets would lower incentives to innovate as they don't have outlets for their products.

The [International Monetary Fund (2025)](#ref-imf2025) magazine contains a series of articles on growth in Europe, and much of the overall message is that greater internal integration is necessary for growth, echoing the logic of the chapter. The calculation of implicit barriers is from [International Monetary Fund (2024)](#ref-imf2024). The comparison of European and U.S. firm values is from [Becker, Benmelech, and Monteiro (2026)](#ref-NBERw35577).

## References

<ul class="prosperity-references">
  <li id="ref-abbg2005">Aghion, Philippe, Nick Bloom, Richard Blundell, Rachel Griffith, and Peter Howitt (2005). "Competition and Innovation: a Inverted-U Relationship." <em>Quarterly Journal of Economics</em> 120(2), pp. 701– 728.</li>
  <li id="ref-NBERw35577">Becker, Bo, Efraim Benmelech, and Joao Monteiro (2026). "The Value Gap: Europe Cannot Scale." <a href="http://www.nber.org/papers/w35577" target="_blank" rel="noopener noreferrer">http://www.nber.org/papers/w35577</a></li>
  <li id="ref-bento2020">Bento, Pedro (2020). "Competition, Innovation, and the Number of Firms." <em>Review of Economic Dynamics</em> 37, pp. 275– 298. <a href="https://ideas.repec.org/a/red/issued/19-249.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/red/issued/19-249.html</a></li>
  <li id="ref-cfrt2015">Caliendo, Lorenzo, Robert C. Feenstra, John Romalis, and Alan M. Taylor (2023). "Tariff Reductions, Entry, and Welfare: Theory and Evidence for the Last Two Decades." <em>IMF Economic Review</em> 71, pp. 817– 851. <a href="https://ideas.repec.org/p/nbr/nberwo/21768.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/21768.html</a></li>
  <li id="ref-costinotrc2014">Costinot, Arnaud and Andres Rodríguez-Clare (2014). "Trade Theory with Numbers: Quantifying the Consequences of Globalization." In <em>Handbook of International Economics</em>, pp. 197– 261. Elsevier. <a href="https://ideas.repec.org/h/eee/intchp/4-197.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/eee/intchp/4-197.html</a></li>
  <li id="ref-imf2024">International Monetary Fund (2024). "Europe: A Recovery Short of Europe&#x27;s Full Potential."</li>
  <li id="ref-imf2025">International Monetary Fund (2025). <em>Finance and Development</em>. International Monetary Fund.</li>
  <li id="ref-rrcsr2016">Ramondo, Natalia, Andres Rodríguez-Clare, and Milagro Saborío-Rodriguez (2016). "Trade, Domestic Frictions, and Scale Effects." <em>American Economic Review</em> 106(10), pp. 3159– 3184. <a href="https://ideas.repec.org/a/aea/aecrev/v106y2016i10p3159-84.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/aea/aecrev/v106y2016i10p3159-84.html</a></li>
  <li id="ref-bds">United States Census Bureau (2025). "Business Dynamics Statistics." <a href="https://www.census.gov/programs-surveys/bds/data.html" target="_blank" rel="noopener noreferrer">https://www.census.gov/programs-surveys/bds/data.html</a></li>
  <li id="ref-walshEntry">Walsh, Conor (2025). "The Entry Multiplier." Working paper.</li>
</ul>
