This page walks through the deployment of the API on the Carolina Cloudapps platform (OpenShift)

# Required software
* [GitHub Desktop](https://desktop.github.com/)
* [UNC VPN](https://uncch.service-now.com/sp?id=kb_article_view&sysparm_article=KB0010155&sys_kb_id=719db1eddb3fa41070551ffa689619eb) or be on the UNC Campus network
* [RStudio](https://www.rstudio.com/products/rstudio/download/) (free version) or your IDE of choice

# Required accounts
* [Carolina Cloudapps](https://cloudapps.unc.edu/subscribe)
* Access to the project account. To gain access, email your Cloudapps username to [acgold](https://github.com/acgold).

# How-to
1. Clone the project from GitHub to your local machine. More info about GitHub [here](https://lab.github.com/githubtraining/introduction-to-github)
2. Make whatever edits you need to using RStudio by opening the project (`.Rproj`) from the GitHub repo and opening and editing the `entrypoint.R` or `plumber.R` files. 
3. Close RStudio after edits are final, saved, and (if you want) tested within Rstudio. Testing & using the API requires a secret API Key. This is available in the project Teams thread (`Web and Database` > `Files` > `Docs` > `SunnyD_API_info.docx`).
4. Push edits to GitHub. Verify that they were pushed by checking the repo online.
5. Go [here](https://console.apps.cloudapps.unc.edu) and sign in, navigate to the project using the project dropdown near the upper left of the screen.
6. Click on the **topology** tab on the left side of the screen and click on the circle icon representing the API (`sunnyd-plumber-api` as of writing).
7. The right sidebar will expand, select the button **start build** that should be visible towards the bottom right of the screen.
8. That’s it! 🎉 Check in a bit that the build has executed successfully by viewing the log of the current container (by clicking **view logs** of the pod that results after the build is complete). Check the url to make sure it is live (don’t forget the docs are located at the url that ends in `/__docs__/`