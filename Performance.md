## Profiling Results for GaussianProcess.predict() (1st)
matrix size|Call|Percentage (elapse time) | function 
---------|---------|--------| --------
||1|4.8     |a = dist.cdist ()
||1|8.6     |a = expX[self.D]*np.exp(-0.5*a)
||1|0.2     |mu = np.dot( a.T, self.invQt)
||10|19.6    |aa = self.inputs[:,d].flatten()[None,:] - testing[:,d].flatten()[:,None]
||10|58.5    |c = a*aa.T
||10|2.0     |deriv[:, d] = expX[d]*np.dot(c.T, self.invQt)

## computational costs 
function|matrix size|computation costs
--------|-----------|-----------------
cdist   |(N,10),(250,10)| N* 250* 10
em      |(N,250),(1)    |N*250
matmul(dot)||
aa   |(250),(N)|250*N
c    |(250,N)(250,N)|250*N


## memory 
problem size = N, parameter numbers P = 10 , M=250

matrix size of 250 * N: aa, a

matrix size of 10 * N:  testing, deriv


N | single | double
----|----|---
1e6|1.9G|3.8G
1e7|19.3G|38.7G
