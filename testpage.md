hi

## Contents
[Common Header](#common)  
[rbind & cbind type operations](#create)  

<a name="common"/>
## Common Header
Run this before any of the examples
```
library('Rcpp')
library('inline')

rcpp_inc <- '
using namespace Rcpp;
using namespace arma;
'

m1 <- matrix(1:16, nr=4)
m2 <- matrix(17:32, nr=4)
v1 <- 1:10
v2 <- 11:20
```

<a name="create"/>
## rbind & cbind type operations
[rbind matrix] (#rbind_mat)  
[cbind matrix] (#cbind_mat)  
[c() vectors] (#c_vec)  
[cbind vectors to a matrix](#cbind_vec_mat)  

<a name="rbind_mat"/>
###rbind w/matrix
```
src <- '
mat m1 = as<mat>(m1in);
mat m2 = as<mat>(m2in);
mat out = join_cols(m1, m2);
return(wrap(out));
'

fn <- cxxfunction(signature(m1in="numeric", m2in="numeric"), src, plugin='RcppArmadillo', rcpp_inc)
res <- fn(m1, m2)
test <- rbind(m1, m2)
all.equal(test, res)
```

<a name="cbind_mat"/>
###cbind w/matrix

```
src <- '
mat m1 = as<mat>(m1in);
mat m2 = as<mat>(m2in);
mat out = join_rows(m1, m2);
return(wrap(out));
'

fn <- cxxfunction(signature(m1in="numeric", m2in="numeric"), src, plugin='RcppArmadillo', rcpp_inc)
res <- fn(m1, m2)
test <- cbind(m1, m2)
all.equal(test, res)
```

<a name="c_vec"/>
###join two vectors, c()
```
src <- '
vec v1 = as<vec>(v1in);
vec v2 = as<vec>(v2in);
vec out = join_cols(v1, v2);
//returns a nx1 matrix
return(wrap(out));
'
fn <- cxxfunction(signature(v1in="numeric", v2in="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

res <- fn(v1, v2)
test <- c(v1, v2)
all.equal(test, as.vector(res))
```

<a name="cbind_vec_mat" />
###cbind vectors to a matrix
```
src <- '
vec v1 = as<vec>(v1in);
vec v2 = as<vec>(v2in);
mat m1;
m1.insert_cols(m1.n_cols, v1);
m1.insert_cols(m1.n_cols, v2);
//return(wrap(m1));

//or know size in advance
mat m2(v1.n_elem, 2);
m2.col(0) = v1;
m2.col(1) = v2;

return(wrap(m2));
'
fn <- cxxfunction(signature(v1in="numeric", v2in="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

res <- fn(v1, v2)
test <- cbind(v1, v2)
all.equal(test, res, check.attributes=F)
```