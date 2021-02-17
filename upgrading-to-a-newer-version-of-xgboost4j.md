```
# First please ensure your local copy of sparklyr is up-to-date as this build
# process requires an up-to-date version of sparklyr for supporting Spark 3.0+
Rscript -e 'remotes::install_github("sparklyr/sparklyr")'

# set your fork of the sparkxgb repo to be the current working directory
cd sparkxgb

mkdir -p internal/xgboost4j-spark
cd internal/xgboost4j-spark

# download the most recent release of xgboost4j
wget https://repo1.maven.org/maven2/ml/dmlc/xgboost4j-spark_2.12/<version>/xgboost4j-spark_2.12-<version>.jar

cd -
# back to the root of your sparkxgb repo and run the build script
Rscript configure.R

# IMPORTANT: now one must update the R/dependencies.R file to ensure packages = "ml.dmlc:xgboost4j-spark_2.12:<version>"
# is present for any distribution of Apache Spark built with Scala 2.12, where <versoin> is the version number of
# the latest release of xgboost4j-spark (also built with Scala 2.12 and therefore will not be compatible with previous
# releases of Apache Spark built with Scala 2.11)

# update local copy of sparkxgb with changes from above and run test cases
Rscript -e 'install.packages(".", repo = NULL)
cd tests
# all test cases should pass with the most recent versions of Spark 2.x and Spark 3.x
NOT_CRAN='true' SPARK_VERSION='3.0.0' Rscript testthat.R
NOT_CRAN='true' SPARK_VERSION='2.4.4' Rscript testthat.R
```