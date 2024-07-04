# Welcome to the tp24-statistical-illusions wiki!

# 1. Overview

**Project Aim:**
The goal of this project is to create a Shiny App in R, showcasing various statistical illusions for use in university statistics lectures.

**Project Description:**
This Shiny App will provide interactive demonstrations of different statistical illusions, helping students understand and visualize complex statistical concepts. The app will include modules such as the Monty Hall Problem, Simpson's Paradox, St. Petersburg Paradox, and more.

# 2. Getting Started

**Prerequisites:**

    `R (version >= 4.0)`
    `RStudio (recommended)`
    `Shiny package in R (install.packages("shiny"))`

**Installation:**

Clone the repository:

`git clone https://github.com/fgoepp/tp24-statistical-illusions.git`


Navigate to the project directory:

`cd tp24-statistical-illusions`


Install required R packages:


`install.packages(c("shiny", "ggplot2", "dplyr"))`

**Running the App:**

Open app.R in RStudio.
Click "Run App" in the top-right corner of the RStudio script editor.

# 4. Adding New Statistical Illusions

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
Ideally, give it the name of your illusion e.g. `berkley_module.R` and save it in the `modules` directory of the project.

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
source("R/berkeley_module.R")
```

Step 7:

In `ui` block add your menuItem to the others

`menuItem("Berkeleys Paradox", tabName = "app4", 
               icon = icon("pie-chart"))`

Step 8:

In `ui` block add your tabItem to the others

`tabItem(tabName = "app4", app4UI("app4"))`

Step 9: 

In `server` block add your app server to the others

`app4Server("app4")`

Step 10:

Save the file and click on `Run App` on top right to see the app and if your illusion was correctly added.