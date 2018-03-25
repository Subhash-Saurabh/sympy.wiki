# Improving the Plotting module
## About Me
### Basic Information
**Name** : Subhash Saurabh

**University** : Indian Institute of Technology, Guwahati

**Major**: Civil Engineering

**Email**: subhashsaurabh419@gmail.com

**Github**: Subhash-Saurabh

**Timezone**: IST (UTC +5:30)

### Personal Background
My name is Subhash Saurabh a third year undergraduate at IIT Guwahati,India.  I was very much interested in learning Mathematics since my high schools. After joining the university, I got exposed towards the field of Computer Science and I was very much interested in it. Even though my major is in Civil Engineering I have therefore taken many courses related to Computer Science and Mathematics such as Probability and Statistics , Real and Complex Analysis, Data Structures and Algorithms and Machine Learning.I have also taken courses such as Solid Mechanics, Structural Engineering (I & II) that will help me in implementing the project.

## Programming Details
### Platform
I am currently using Ubuntu 14.04 LTS and Atom as my primary text editor as it is open source, there are many plugins available and most important it has autocomplete feature which helps to write code faster. 

### Experience
I have 2+ year of experience with python and I have used it for Data Science(pandas, numpy, sklearn) , web scrapping (BeautifulSoup), and for many other programming related work. One of the projects that I did related to programming is [Genome Assembling](https://www.coursera.org/learn/assembling-genomes) (designing an algorithm to find the genome from its read).
I have a good level of understanding of git and I think it will be sufficient to complete this project.

One of the most interesting feature of sympy is it's ability to solve indefinite integrals.
For example
```
>>> Integral(x**4*sin(3*x),x).doit()
-x**4*cos(3*x)/3 + 4*x**3*sin(3*x)/9 + 4*x**2*cos(3*x)/9 - 8*x*sin(3*x)/27 - 8*cos(3*x)/81
```

## Contributions
I got introduced to sympy in Nov 2017. Since then I have made several pull request to the sympy repository.
Here is the list of my pull request.
### Merged
* [Added simplification of mul having args as units, prefixes and other arguments](https://github.com/sympy/sympy/pull/14403)
* [Corrected latex printing of units containing underscores](https://github.com/sympy/sympy/pull/14271)
* [Faster implementation of sample function in drv_types ](https://github.com/sympy/sympy/pull/14236)
* [Made changes to resolve errors with mul and div in prefixes](https://github.com/sympy/sympy/pull/14002)
* [ Fixed issue of wrong prefixes under multiplication](https://github.com/sympy/sympy/pull/13983)
* [Made changes to ensure no precision loss of Float on computing Jordan_form](https://github.com/sympy/sympy/pull/13982)
* [Removed backslash-escaping of square brackets](https://github.com/sympy/sympy/pull/13971)
* [Added abbreviated printing for units](https://github.com/sympy/sympy/pull/13962)
* [Resolved error during substitution of Quantities](https://github.com/sympy/sympy/pull/13855)
* [Fixed a typo in mechanics documentation](https://github.com/sympy/sympy/pull/13837)
* [Added angular quantities printing in latex and pretty](https://github.com/sympy/sympy/pull/13806)
* [User defined values in mul_symbol in latex](https://github.com/sympy/sympy/pull/13798)
* [Implemented presentation mathML printer](https://github.com/sympy/sympy/pull/13794)
* [Fixed issue of simplify error in sinc](https://github.com/sympy/sympy/pull/13761)
* [Fixed Documentation of gamma function](https://github.com/sympy/sympy/pull/13748)
* [Fix missing parentheses in LaTex and pprint output](https://github.com/sympy/sympy/pull/13673)

### Unmerged
* [Added support of continuum_mechanics with units](https://github.com/sympy/sympy/pull/14409)
* [Added ascii printing for symbols](https://github.com/sympy/sympy/pull/13964)
* [Fix Problem with substitution and paranthesis handling](https://github.com/sympy/sympy/pull/13734) (**Sympy's Turn**)

## Project
### 1. Adding Mayavi as Backend for 3D Plotting.
 Mayavi is a tool for easy and interactive visualization of data, with seamless integration with Python scientific libraries.
`Matplotlib` does not work well with volumes (as opposed to surfaces) therefore it is important to add `Mayavi` as a backend.
The idea to add mayavi was also proposed in issue[#6567](https://github.com/sympy/sympy/issues/6567).

Therefore class `MayaviBackend` will be implemented in plotting/plot.py. Addition of this backend will enable better plotting of `3DContourPlot`.

### 2. Adding Bokeh as Backend for 2D Plotting.
Bokeh is a Python interactive visualization library that targets modern web browsers for presentation.This was also mentioned in issue [#11469](https://github.com/sympy/sympy/issues/11469).

### 3. 2D and 3D Density Plots.
A Density Plot visualizes the distribution of data over a continuous interval or time period. It is a variation of a Histogram that uses kernel smoothing to plot values, allowing for smoother distributions by smoothing out the noise.

         ![DensityPlot](https://preview.ibb.co/m1NyVS/density_Plot.png)

### 4. 2D and 3D vector Field Plots.

Vector Field can be plotted using `Matplotlib` or `Bokeh` as backend.

         ![VectorPlot](https://image.ibb.co/gMA277/vectorplot.png)
### 5.
## References
* [Mayavi](http://code.enthought.com/pages/mayavi-project.html)
* [Bokeh User Guide](https://bokeh.pydata.org/en/latest/docs/user_guide/quickstart.html#userguide-quickstart)
* [https://datavizcatalogue.com/methods/density_plot.html](https://datavizcatalogue.com/methods/density_plot.html)