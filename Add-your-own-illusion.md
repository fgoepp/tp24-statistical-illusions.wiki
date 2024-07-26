# Adding New Statistical Illusions

To add your own statistical illusion to the Shiny App, follow these steps:

Step 1: 

If you did not already clone the repository do it in your preferred directory on your PC/laptop:

`git clone https://github.com/fgoepp/tp24-statistical-illusions.git`

Step 2: 

Navigate to project directory:

`cd tp24-statistical-illusions`

Step 3:

Create a branch for your statistical illusion or feature that you want to add:

`git checkout -b branch-name`

You created a branch to commit to! Now we need the file for your illusion.

For that open RStudio.

Step 4:

Now in RStudio, you have a console on the bottom panel. With command `getwd()`you get your working directory.
It is important to set the working directory to the directory where the `app.R` file is stored.
You can find out by opening a terminal, navigate to the directory of the repo cloned and execute command `pwd`.

Copy that path and go back into RStudio console and execute `setwd("path/to/directory")`. 

Step 5:

After setting the working directory, you can create new R script, which includes the code for your new statistical illusion.
Ideally, give it the name of your illusion e.g. `app5_module.R` and save it in the `modules` directory of the project.

Step 6:

After adding your code, open the `app.R` file. You see something like this:
```
# source module files
source("R/home_module.R")
source("R/app1_module.R")
source("R/app2_module.R")
source("R/app3_module.R")
source("R/app4_module.R")
```
Simply add your module underneath so you get

```
# source module files
source("R/home_module.R")
source("R/app1_module.R")
source("R/app2_module.R")
source("R/app3_module.R")
source("R/app4_module.R")
source("R/app5_module.R")
```

Step 7:

In `ui` block add your menuItem to the others. The name should be the name of your Illusion (e.g Berkeleys Paradox).

`menuItem("Berkeleys Paradox", tabName = "app5", 
               icon = icon("pie-chart"))`

Step 8:

In `ui` block add your tabItem to the others

`tabItem(tabName = "app5", app5UI("app5"))`

Step 9: 

In `server` block add your app server to the others

`app5Server("app5")`

Step 10:

Save the file and click on `Run App` on top right to see the app and if your illusion was correctly added.
