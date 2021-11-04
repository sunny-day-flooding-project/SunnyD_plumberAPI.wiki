# Use
The main use of this API is to read/write water level, temperature, and pressure data to a PostgreSQL database on [Carolina Cloudapps](https://cloudapps.unc.edu) from Raspberry Pis deployed in the field. 

# Stack
The API is made with [Plumber](https://www.rplumber.io), an R package that converts R code into an API. Red Hat's OpenShift platform is used to create and host a Docker container made from the R code and Dockerfile within this GitHub repo. 

# Docs
📚 View the Docs [here](https://api-sunnydayflood.apps.cloudapps.unc.edu/__docs__/)