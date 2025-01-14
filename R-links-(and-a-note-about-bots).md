Most of what is here (for now) comes from wikis on my lab's GitHub for [R](https://github.com/temporalecologylab/labgit/wiki/R-resources-(starting-up-plus)) and [Stan](https://github.com/temporalecologylab/labgit/wiki/Stan-stuff) 

# R
[Get started with Swirl](https://swirlstats.com/students.html) (this includes info on installing RStudio)

[Rstudio](https://rstudio.com/products/rstudio/download/) (we use the free version!, but see some [notes](https://github.com/temporalecologylab/labgit/wiki/R-resources-(starting-up-plus)#some-notes-on-rstudio) below)

Software Carpentry's [R for Reproducible Scientific Analysis](https://swcarpentry.github.io/r-novice-gapminder/) -- list (with links) of their courses to take

[Dolph maintains a friendly website on how to get started in R](https://www.zoology.ubc.ca/~schluter/R/)

## How to write readable R code
These are rules according to Lizzie, they may seem anal-retentive and in some ways they are, but these formatting rules are standard for R and make your code easier to read; they communicate to others that you care about making your code readable (more info [here](https://www.khanacademy.org/computing/computer-programming/programming/writing-clean-code/pt/readable-code) and [here](https://www.freecodecamp.org/news/the-junior-developers-guide-to-writing-super-clean-and-readable-code-cd2568e08aae/)).
1. Use the assign key (<-) when appropriate instead of using the equals (=) key too much.
2. Use space where appropriate and consistently. For example use one white space after and before assign, before commas, etc..
`new.dataframe <- old.dataframe`
not ...
`new.dataframe<-old.dataframe`
3. Do not reference rows or columns by numbers, reference by names or logical subsets (this is both easier to read and much safer).
4. Don't use `T' as a shorthand for TRUE.
5. Indent four spaces for a line that wraps (or two spaces, or just something consistent).
6. Comment your code.
7. Be consistent in using underscores or dots to separate things (old.dataframe or old_dataframe), do not use both in the same file or project if you can manage it (I am bad at this, but I hope to get better).
8. Put sensible things together. For example, introduce all the variables you're about to use together versus as you think of them.

See also [SWC's Best Practices for Writing R Code](http://swcarpentry.github.io/r-novice-inflammation/06-best-practices-R/)

# Using bots to help you...

I don't much care if you use chatGPT or similar to help you code, but you need to write intelligible code and _I strongly suggest_ you use [unit testing](https://www.geeksforgeeks.org/unit-testing-in-r-programming/) or some other method to make sure your code does what you think it does. 

**Highly recommended:** This SWC (Software Carpentry) [overview of debugging](https://swcarpentry.github.io/python-novice-inflammation/11-debugging/index.html) is technically for Python, but has very little Python and code and generally applies to R.

