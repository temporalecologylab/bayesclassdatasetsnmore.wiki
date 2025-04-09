If you submitted homework you should have received comments from me!

Some things applied to many people so I just put them here.

* Mike Betancourt also has diagnostics (you need to download his R script then source it to get the functions): https://github.com/betanalpha/mcmc_diagnostics/blob/main/rstan/rstan_demo.pdf
* Don't put whiskers on your uncertainty (error) bars because it draws the reader's attention to the EDGE of your data and statistically, that's the most unlikely value, so [don't do it](https://statmodeling.stat.columbia.edu/2011/07/26/any-good-articles-on-the-use-of-error-bars/) 
* Try to index things by their names instead of indexing by numbers (so `["25\%", 1] `instead of `[3,1] `for example). You'd be surprised how often you re-run it and don't notice that something has changed and you're pulling the wrong thing now if you index by numbers only (whereas indexing even part by a number can cause it to break instead of grabbing something else). 
* Always try to leave time to make your graphs better meaning adjust the size so they are easy to see, make up labels anyone can understand instead of defaults etc.
*  Stan has updated and some of my code no longer will run because `int[] y `should become `array[] int y`

For your homework, I graded on how much you got done and how well you did, while trying to scale for your skill level when you arrived at the class. This means you'll see comments that are tips or suggestions that likely did not impact your grade (for example, comments on how to improve your plotting or check your parameter values better generally did not cost you any points against your grade).

_I could generally not review everyone's code to the level of catching bugs or issues. If you had a concern/question about a way you coded something or output that you got, please tell me and I can take another look.  _