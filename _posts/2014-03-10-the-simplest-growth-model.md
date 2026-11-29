---
layout: single
title: The Simplest Growth Model
date: 2014-03-10 02:19:46.000000000 -05:00
published: true
categories: feed
tags: theory
---

*This is an idea for a new way of introducing growth theory. Given that productivity growth is the source of long-run growth, it seems to make sense to start with that, rather than with the Solow model.*

Let's write down a very simple model of economic growth. Let total output ${Y}$ be determined by

$$  Y = A L $$

where ${A}$ is a measure of labor productivity, and ${L}$ is the number of workers. If we divide through by ${L}$, then we get a measure of output per worker. To keep notation clean, let ${y = Y/L}$ be output per worker, so that now we have

$$  y = A $$

as our model of economic growth. Basically, output per worker is simply equal to labor productivity ${A}$.

From this we know that the time path of output per worker is simply the same as the time path of labor productivity, ${A}$. So what determines the time path of labor productivity? We'll assume that it is growing at a constant rate, meaning that it goes up by the same percent every period of time,

$$  A(t) = A(0) e^{g t}. $$

Here, we've written ${A(t)}$ to be clear that we mean labor productivity at any given time ${t}$. ${A(0)}$ is labor productivity in the initial moment of time. The exponential term says that labor productivity grows at the rate ${g}$ over time.

The exponential term implies, perhaps not surprisingly, exponential growth. You get exponential growth when something goes up by the same percent every period of time. If ${g = 0.02}$, then we have 2% growth. At time zero, labor productivity is just ${A(0)}$. When ${t=2}$, then ${A(2) = A(0)e^{.02(2)} = 1.041 A(0)}$, or labor productivity is a little more than 4% higher than at time zero. When ${t=10}$, ${A(10)=A(0)e{.02(10)}=1.221}$, or labor productivity is more than 22% higher than at time zero.

It may not seem obvious, but output per worker in the U.S. and most other developed nations displays exponential growth. Our model matches that, as

$$  y(t) = A(0) e^{g t}. $$

These countries also tend to have a similar growth rate of about 1.8%, or ${g=0.018}$. Seeing this in a figure, though, is difficult. Graphing ${y}$ over time for the U.S. gives you a curve that quickly accelerates upwards and is almost off the page. Graphs like this will also make it difficult to compare countries to one another.

For that reason, among others, we like to work with the natural log of output per worker, ${\ln{y(t)}}$. Taking natural logs of ${y(t)}$ gives us

$$  \ln{y(t)} = \ln{A(0)} + g t.  $$

This is an equation that says the natural log of output per worker is a linear function of time, ${t}$. If we graph ${\ln{y(t)}}$ against ${t}$, we get a straight line, similar to the trend line we drew in the figure for U.S. output per worker.

We can calculate the growth rate of output per worker by taking the derivative of ([5](#eq_lny)) with respect to time. This results in the following

$$  \frac{\dot{y}}{y} = g. $$

The value of ${A(0)}$ is fixed, so the derivative of it with respect to time is just zero. The notation ${\dot{y}/y}$ is a shorthand way of writing the growth rate. ${\dot{y}}$ is the absolute change in output per worker at any given moment, and by dividing by ${y}$ we get that change relative to the level of output per worker. This means that ${\dot{y}/y}$ is essentially the percent change in output per worker at any given moment.

That's it for the simple growth model. Output per worker depends on labor productivity ${A(t)}$, and labor productivity grows at a constant rate ${g}$, which means output per worker grows at that same rate. Despite the mechanical simplicity, this model helps us be clear when we are talking about the growth experiences of different countries. It allows us to distinguish between two forces determining output per worker.

- *Level effects:* These refer to ${A(0)}$, the intercept of the line in ([5](#eq_lny))
- *Growth effects:* These refer to ${g}$, the slope of the line in ([5](#eq_lny))

Looking at the data over the long run, the general impression we get that the growth rate ${g}$ is similar across countries, and they differ mainly because of level effects. That is, ${A(0)_{Japan}}$ appears to be lower than ${A(0)_{US}}$, but the growth rate ${g}$ is very similar. Theories of economic growth should be consistent with these facts. Things like investment rates, schooling, and social infrastructure are important determinants of level effects, ${A(0)}$, but they have no effect on the growth rate, ${g}$. Under plausible assumptions, theories of endogenous innovation will suggest that the growth rate, ${g}$, is identical across countries.

There are some facts, though, that this simple growth model cannot account for. Namely, there are notable cases where output per worker grows more quickly or more slowly than ${g}$. China, for example, over the last 30 years has grown much faster than the U.S. or Japan. South Korea had a similar growth miracle, starting in about 1960 and lasting until the 2000's. Germany, from World War II until about 1980, grew at a very accelerated pace compared to the U.S. in the same period. How do we reconcile these facts with the assertion above that ${g}$ is the same for all countries?

The key is noting that these growth accelerations were temporary. Germany grew very quickly, but after 1980 its growth rate fell back to a value nearly identical to the U.S. South Korea's growth rate has diminshed as well in the 2000's. What appears to be happening is that once output per worker approaches a frontier level, generally defined by the U.S., growth slows down. While China continues to grow quickly, it has not approached the U.S. level of output per worker.

Looking at these countries, what appears to be happening is that there is a level effect, or their ${A(0)}$ has shifted up. However, it seems to take them a long time to move from their old level to the new, higher level. We call the temporary growth spurt that occurs when a country moves between levels *transitional growth*. Output per worker grows faster than ${g}$ temporarily - although this could last a few decades - but then growth returns to the rate ${g}$.

Our simple model doesn't offer a way of understanding this transitional growth. The first major extension we'll make to this simple model is to add physical capital, which has to be slowly accumulated over time. Because of this slow accumulation, the economy will take an extended time to fully respond to a level effect.
