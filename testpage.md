hi

## Contents
[Common Header](#common)  
[rbind & cbind type operations](#create)  
[Subsetting & Selection](#subset)  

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
[rbind vectors to a matrix](#rbind_vec_mat)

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

<a name="rbind_vec_mat" />
###rbind vectors to a matrix
```
src <- '
vec v1 = as<vec>(v1in);
vec v2 = as<vec>(v2in);

mat m1;
//vecs are column vectors so transpose
m1.insert_rows(m1.n_rows, v1.t());
m1.insert_rows(m1.n_rows, v2.t());

//return(wrap(m1));

mat m2(2, v1.n_elem);
m2.row(0) = v1.t();
m2.row(1) = v2.t();
return(wrap(m2));
'
fn <- cxxfunction(signature(v1in="numeric", v2in="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

res <- fn(v1, v2)
test <- rbind(v1, v2)
all.equal(test, res, check.attributes=F)
```

<a name="subset"/>
##Subsetting & Selection

Arma indexes start from, subtract 1 from indexes passed from R to arma, and add 1 to indexes returned from arma to R.

[Subset vector, contiguous](#sub_vec)  
[Subset vector, non-contiguous](#sub_vec_nc)  
[Subset matrix by rows, contiguous](#sub_mat_rows)  
[Subset matrix by rows, non-contiguous](#sub_mat_rows_nc)  
[Subset matrix by columns, contiguous](#sub_mat_cols)  
[Subset matrix by columns, non-contiguous](#sub_mat_cols_nc)  


<a name="sub_vec" />
###Subset vector, contiguous 
```
src <- '
vec v1 = as<vec>(v1in);
int from = as<int>(fromin) - 1;
int to = as<int>(toin) - 1;
vec subset = v1.subvec(from, to);
return(wrap(subset));
'
fn <- cxxfunction(signature(v1in="numeric", fromin="numeric", toin="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

res <- fn(v1, 3, 7)
test <- v1[3:7]
all.equal(test, as.vector(res))
```

<a name="sub_vec_nc"/>
###Subset vector, non-contiguous 
```
src <- '
vec v1 = as<vec>(v1in);
uvec idx = as<uvec>(idxin) - 1;
vec subset = v1.elem(idx);
return(wrap(subset));
'
fn <- cxxfunction(signature(v1in="numeric", idxin="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

idx <- sample.int(length(v1), 5)
res <- fn(v1, idx)
test <- v1[idx]
all.equal(test, as.vector(res))
```

<a name="sub_mat_rows" />
###Subset matrix by rows, contiguous 
```
src <- '
mat m1 = as<mat>(m1in);
int from = as<int>(fromin) - 1;
int to = as<int>(toin) - 1;
mat s1 = m1.rows(from, to);
//return(wrap(s1));

mat s2 = m1(span(from, to), span::all);
return(wrap(s2));
'
fn <- cxxfunction(signature(m1in="numeric", fromin="numeric", toin="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

res <- fn(m1, 2, 3)
test <- m1[2:3,]
all.equal(test, res)
```

<a name="sub_mat_rows_nc" />
###Subset matrix by rows, non-contiguous 
```
src <- '
mat m1 = as<mat>(m1in);
uvec idx = as<uvec>(idxin) - 1;
mat s1 = m1.rows(idx);
return(wrap(s1));
'
fn <- cxxfunction(signature(m1in="numeric", idxin="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

m4 <- matrix(1:30, nc=3)
idx <- sample.int(nrow(m4), 5)
res <- fn(m4, idx)
test <- m4[idx,]
all.equal(test, res)
```

<a name="sub_mat_cols"/>
###Subset matrix by columns, contiguous 
```
src <- '
mat m1 = as<mat>(m1in);
int from = as<int>(fromin) - 1;
int to = as<int>(toin) - 1;
mat s1 = m1.cols(from, to);
//return(wrap(s1));

mat s2 = m1(span::all, span(from, to));
return(wrap(s2));
'
fn <- cxxfunction(signature(m1in="numeric", fromin="numeric", toin="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

res <- fn(m1, 2, 3)
test <- m1[,2:3]
all.equal(test, res)
```

<a name="sub_mat_cols_nc"/>
###Subset matrix by columns, non-contiguous 
```
src <- '
mat m1 = as<mat>(m1in);
uvec idx = as<uvec>(idxin) - 1;
mat s1 = m1.cols(idx);
return(wrap(s1));
'
fn <- cxxfunction(signature(m1in="numeric", idxin="numeric"), src, plugin='RcppArmadillo', rcpp_inc)

m4 <- matrix(1:30, nr=3)
idx <- sample.int(ncol(m4), 5)
res <- fn(m4, idx)
test <- m4[,idx]
all.equal(test, res)
```
