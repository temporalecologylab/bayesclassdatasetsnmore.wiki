### Cores
If you want to use ALL cores on your machine, you can write this code at the top of your R script.
`options(mc.cores = parallel::detectCores())`