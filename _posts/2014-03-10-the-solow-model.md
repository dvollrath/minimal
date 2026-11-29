---
layout: single
title: The Solow Model
date: 2014-03-10 03:28:42.000000000 -05:00
published: true
categories: feed
tags: theory
---

*This is another idea for modifying how to teach the Solow model. One thing I'd like to do is go immediately to including productivity - it follows cleanly from the simplest growth model. Second, I think it might be nice to work with the K/Y ratio immediately. In this way, I think you can actually skip using the whole "k-tilde" thing. And, *gasp*, do away with the traditional Solow diagram.*

The simplest growth model doesn't allow for transitional growth, and this due to the fact that it does not allow for capital, a factor of production that can only be slowly accumulated over time. The Solow Model is a standard model of economic growth that includes capital, and will be better able to account for the transitional growth that we see in several countries.

Production in the Solow Model takes place according to the following function

$$  Y = K^{\alpha}(AL)^{1-\alpha}. $$

${K}$ is the stock of physical capital used in production, and ${A}$ and ${L}$ are defined just as they were in our simple growth model. So the production function here is just a modification of the simple model to include capital. The coefficient ${\alpha}$ is a weight telling us how important capital or ${AL}$ are in determining output.

To analyze this model, we're going to rewrite the production function. Divide both sides of the function by ${Y^{\alpha}}$, giving us

$$  Y^{1-\alpha} = \left(\frac{K}{Y}\right)^{\alpha} (AL)^{1-\alpha} $$

and then take both sides to the ${1/(1-\alpha)}$ power, which gives us the following expression

$$  Y = \left(\frac{K}{Y}\right)^{\alpha/(1-\alpha)} AL. $$

In per capita terms, this is

$$  y = \left(\frac{K}{Y}\right)^{\alpha/(1-\alpha)} A.  $$

Output per worker thus depends not just on ${A}$, but also on the capital-output ratio, ${K/Y}$.

So to understand the role of capital in economic growth, we need to understand the capital-output ratio and how it changes over time. We'll start by looking at the balanced growth path, and then turn to situations where the economy is not on the balanced growth path (BGP).

One fact about the BGP is that the return to capital, ${r}$, is constant. The return to capital is ${r = \alpha Y/K}$, which depends (negatively) on the capital-output ratio (the return to capital is just the marginal product of capital). If ${r}$ is constant on the BGP, then it must be that ${K/Y}$ is constant on the BGP as well. What does this mean? It means that ${K/Y}$ can have a level effect on output per worker, but has no growth effect. To see this more clearly, take logs of output per worker,

$$  \ln y(t) = \frac{\alpha}{1-\alpha} \ln\left(\frac{K}{Y}\right) + \ln A(t) $$

and then plug in what we know about how ${A(t)}$ moves over time,

$$  \ln y(t) = \frac{\alpha}{1-\alpha} \ln\left(\frac{K}{Y}\right) + \ln A(0) + gt. $$

The capital-output ratio affects the intercept of this line -- a level effect -- alongside ${A(0)}$. The slope of this line -- the growth rate -- is still ${g}$.

The capital/output ratio is constant along the BGP, and has no effect on the growth rate on the BGP. But what if the economy is not on the BGP? Then it will be the case that ${K/Y}$ affects the growth rate of output per worker, because the ${K/Y}$ ratio will not be constant. More precisely, the growth rate of capital/output is

$$  \frac{\dot{K/Y}}{K/Y} = \frac{\dot{K}}{K} - \frac{\dot{Y}}{Y}.$$

So the ${K/Y}$ ratio will change if capital grows more quickly or more slowly than output. First, capital accumulates as follows

$$  \dot{K} = s Y - \delta K $$

where ${\dot{K}}$ is the change in the capital stock. ${s}$ is the savings rate, the fraction of output that the economy sets aside to invest in new capital goods, so that ${sY}$ is the total amount of new investment. ${\delta}$ is the depreciation rate, the fraction of the existing capital stock that breaks or becomes obsolete at any given moment.

To find the growth rate of capital, divide through the above equation by ${K}$ to get

$$  \frac{\dot{K}}{K} = s\frac{Y}{K} - \delta.$$

You can see that the growth rate of capital depends on the capital/output ratio itself.

The growth rate of output is

$$  \frac{\dot{Y}}{Y} = \alpha \frac{\dot{K}}{K} + (1-\alpha)\frac{\dot{A}}{A} + (1-\alpha)\frac{\dot{L}}{L}. $$

Now, with ([7](#eq_ky)), and using what we know about growth in capital and output, we have

$$  \frac{\dot{K/Y}}{K/Y} = (1-\alpha)\left(s\frac{Y}{K} - \delta - g - n \right) $$

where we've plugged in that ${\dot{A}/A = g}$, and ${\dot{L}/L = n}$.

Re-arranging a bit, the capital output ratio is growing if

$$  \frac{K}{Y} < \frac{s}{\delta + n + g}, $$

and growing if the capital/output ratio is larger than the value on the right-hand side. In other words, if the capital stock is relatively small, then it will have a tendency to grow faster than output, raising the ${K/Y}$ ratio. Eventually ${K/Y = s/(\delta+n+g)}$, the steady state value, and the ${K/Y}$ ratio stops changing.

What is happening to growth in output per worker? If ${K/Y < s/(\delta+n+g)}$ then the ${K/Y}$ ratio is growing, and so output per worker is growing faster than ${g}$. So the temporarily fast growth in output per worker in Germany or Japan would be because they found themselves with a ${K/Y}$ ratio below their steady state value. How would this occur? It's easier to see how this works if we re-write the ${K/Y}$ ratio slightly

$$  \frac{K}{Y} = \frac{K}{K^{\alpha}(AL)^{1-\alpha}} = \left(\frac{K}{AL}\right)^{1-\alpha}. $$

From this we can see that the ${K/Y}$ ratio would be particularly low if the capital stock, ${K}$, were to be reduced. This is what happened in Germany, to a large extent, after World War II. The capital stock was destroyed, so ${K/AL}$ fell sharply. This made ${K/Y}$ fall below the steady state value, which meant that there was growth in the ${K/Y}$ ratio, and so growth in output per worker greater than ${g}$.

A slightly different situation describes South Korea. There, we can think of there being a level effect on ${A}$, an advance in productivity. This also makes ${K/AL}$ fall sharply, and again causes growth in ${K/Y}$ and growth in output per worker faster than ${g}$. But in both this case and in Germany's, as the ${K/Y}$ ratio grows it approaches the steady state value and growth in output per worker slows down to ${g}$ again.
