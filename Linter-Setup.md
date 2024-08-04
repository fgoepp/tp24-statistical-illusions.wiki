The tidyverse styleguide, according to which we are orientating ourselves, is implemented as part of the R packages "lintr" and "styler". Hence, we can use those packages without larger setup barriers. We use the lintr to control whether our written code aligns with the styleguide while the styler actively styles the file automatically.
1. Install the packages: `install.packages(c("styler", "lintr"))`
2. Call the lintr and styler (Caution: You need to save your file **before** using the lintr to evaluate the current state):

   a. By using the addins button in R Studio:

      i. Search for the addins button:

      ![image](https://github.com/fgoepp/tp24-statistical-illusions/assets/140244580/5a642b87-0e6f-40a0-9ba9-bd7a79b8ecfb)

      ii. Search for lintr/ styler and choose your action from the dropdown menu:

      ![image](https://github.com/fgoepp/tp24-statistical-illusions/assets/140244580/609e12c5-a99f-4747-97ef-dd95d0b1cbed)

   b. By using commands in the R console:
* lintr:::addin_lint() to check whether the style of the current document aligns with the desired tidyverse style
* lintr:::addin_lint_package() to check whether the style of the current package aligns with the desired tidyverse style
* styler:::style_active_file() to style the current document in terms of the tidyverse styleguide
* styler:::style_active_pkg() to style the current package in terms of the tidyverse styleguide

