# Homework 3

+++ {"part": "abstract"} 
+++
 

## Question 1
### 
The portfolio allocation problem is 
$$
\begin{aligned}
\max_{\bar \omega}~~ & \mathbb{E}_t[R_{o,t+1} +\bar \omega' xR_{t+1}  ] \\
& - 0.5 \gamma_t (\bar \omega' \Sigma_{xR,t}\bar \omega +\Sigma_{R_o,t}+2\cdot\bar \omega' \mathbb{Cov}_t(R_{o,t+1},xR_{t+1})  ) ,
\end{aligned}
$$
where $\Sigma_{xR,t}:=\mathbb{Var}_t( xR_{t+1})$ and  $\Sigma_{R_o,t}:=\mathbb{Var}_t(R_{o,t+1} )$. FOC w.r.t $\bar \omega$:
$$ 
\mathbb{E}_t[  xR   ] - 0.5 \gamma_t (  2 \Sigma_{xR,t}\bar \omega  +2\cdot  \mathbb{Cov}_t(R_{o,t+1},xR_{t+1})  )  =0
$$
The optimal portfolio allocation is thus
$$
\bar \omega_{\gamma,t} = \frac{1}{\gamma_t}  \Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR   ]  - \Sigma_{xR,t}^{-1}  \mathbb{Cov}_t(R_{o },xR ).
$$
When a risk-free asset exists, let $R_{o,t+1} = R_{f,t}$ and $\mathbb{Cov}_t(R_{o },xR) =0$. Thus, 

$$
\bar \omega_{\gamma,t} = \frac{1}{\gamma_t}  \Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR   ] .
$$

###
Assume representative agent $\bar \omega_{\gamma,t} =\bar\omega_{m,t} $. Then we have 

$$
\begin{aligned}
\gamma_t \cdot \mathbb{Cov}_t(R_{w},xR ) &=\gamma_t \cdot \mathbb{Cov}_t(R_{o } +\bar \omega_{\gamma,t}' xR  ,xR ) \\
& = \gamma_t \cdot \mathbb{Cov}_t(R_{o }  ,xR ) \\
& ~~~~ + \gamma_t \cdot \mathbb{Cov}_t( [\frac{1}{\gamma_t}  \Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR   ]  - \Sigma_{xR,t}^{-1}  \mathbb{Cov}_t(R_{o },xR )]' xR  ,xR ) \\
& = \gamma_t \cdot \mathbb{Cov}_t(R_{o }  ,xR )  
+ \gamma_t \cdot \Sigma_{xR,t}   [\frac{1}{\gamma_t}  \Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR   ]  - \Sigma_{xR,t}^{-1}  \mathbb{Cov}_t(R_{o },xR )]   \\
& = \mathbb{E}_t[  xR   ]   +  \gamma_t \cdot \mathbb{Cov}_t(R_{o }  ,xR )   - \gamma_t \cdot \mathbb{Cov}_t(R_{o }  ,xR )  \\
& =\mathbb{E}_t[  xR   ] 
\end{aligned} 
$$
Specifically, the SPF prices itself, which means that 
$$
\mathbb{E}_t[  xR_w ] = \gamma_t \cdot \mathbb{Cov}_t(R_{w}, xR_w  ) = \gamma_t \cdot\mathbb{Var}_t(R_{w}  ) -\gamma_t \cdot \mathbb{Cov}_t(R_{o},  R_w  )
$$

Thus, 
$$ 
\begin{aligned}
\mathbb{E}_t[  xR_j   ]  &= \gamma_t \cdot \mathbb{Cov}_t(R_{w},xR_j ) \\
&= \gamma_t \cdot   \frac{\mathbb{Cov}_t(R_{w},xR_j ) }{\mathbb{Var}_t(R_{w}  ) } \frac{  \mathbb{Var}_t(R_{w}  )}{ \mathbb{E}_t[  xR_w ]} \mathbb{E}_t[  xR_w ]\\
&= \beta_{j,t} \cdot  \mathbb{E}_t[  xR_w ]
\end{aligned}
$$


```{raw:typst}
#set page(margin: auto)
#let diff = sym.partial
```

### Sharpe Ratio
$$
\mathbb{SR}_t = \frac{\mathbb{E}_t[ \bar \omega_t' xR_{t+1}  ]}{ \mathbb{Vol}_t [\bar \omega_t' xR_{t+1} ]} = \frac{\bar \omega_t' \mathbb{E}_t[  xR  ]}{ \sqrt {\bar \omega_t' \Sigma_{xR,t} \bar \omega_t }}
$$
FOC w.r.t $\bar \omega_t$:

$$
\begin{aligned}
\frac{\partial \mathbb{SR}_t}{\partial \bar \omega_t}  & = 
\frac{ \sqrt {\bar \omega_t' \Sigma_{xR,t} \bar \omega_t } \mathbb{E}_t[  xR  ]  }{  \bar \omega_t' \Sigma_{xR,t} \bar \omega_t } - \frac{\frac{  \Sigma_{xR,t} \bar \omega_t}{\sqrt {\bar \omega_t' \Sigma_{xR,t} \bar \omega_t }}\bar \omega_t'  \mathbb{E}_t[  xR  ]  }{  \bar \omega_t' \Sigma_{xR,t} \bar \omega_t } \\
& = 
\frac{  \bar \omega_t' \Sigma_{xR,t} \bar \omega_t   \mathbb{E}_t[  xR  ]   -    \bar \omega_t'  \mathbb{E}_t[  xR  ] \Sigma_{xR,t} \bar \omega_t }{  (\bar \omega_t' \Sigma_{xR,t} \bar \omega_t )^{3/2}}  =0
\end{aligned}
$$
We can get 
$$
 \bar \omega_t  = \frac{\bar \omega_t' \Sigma_{xR,t} \bar \omega_t }{\bar \omega_t'  \mathbb{E}_t[  xR  ] } ~~\Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR  ]
$$

Imposing $\mathbb{1}'\bar \omega_{max,t}  =1$, we can get 
$$\bar \omega_{max,t}  =\frac{\Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR  ]}{\mathbb{1}' \Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR  ]}. $$

This textbook method of deriving optimal sharpe ratio portfolio is too ad-hoc to me. I would prefer another method. First solve minimizing variance problem given portfolio weights constraint and target portfolio return $\mu$, then maximize the sharpe ratio by choosing target portfolio return $\mu$.

$$
\min_{\bar \omega_t} ~~ \frac{1}{2}\bar \omega_t' \Sigma_{xR} \bar \omega_t, ~~~s.t. ~ \bar \omega_t' \mathbb{E}_t[  xR  ] \geq\mu, 1 = \mathbb{1}'\bar \omega_{ t}
$$
Lagrangian for this maximization problem is 
$$
L =\frac{1}{2} \bar \omega_t' \Sigma_{xR} \bar \omega_t + \lambda [\bar \omega_t' \mathbb{E}_t[  xR  ] - \mu]+ \gamma [ \mathbb{1}'\bar \omega_{ t} -1]
$$
FOC is 
$$
\frac{\partial L}{\partial \bar \omega_t'} = \Sigma_{xR} \bar \omega_t + \lambda \mathbb{E}_t[  xR  ] + \gamma  \mathbb{1} = 0,
$$
where 
$$
\bar \omega_t^* = \lambda  \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] + \gamma \Sigma_{xR}^{-1} \mathbb{1},
$$
and 
$$
 \bar \omega_t' \Sigma_{xR} \bar \omega_t = - \lambda \bar \omega_t' \mathbb{E}_t[  xR  ]- \gamma \bar \omega_t' \mathbb{1} =  - \lambda \mu - \gamma .
$$
The complementary slackness condition is 
$$
\lambda, \gamma \geq 0,  ~~\mathbb{1}'\bar \omega_{ t} -1 =0,  ~~\lambda [\bar \omega_t' \mathbb{E}_t[  xR  ] - \mu] =0, ~~\bar \omega_t' \mathbb{E}_t[  xR  ] - \mu \geq 0.
$$

As two conditions will eventually bind, on the left hand side of $\bar \omega_t^*$, let's multiply $\mathbb{E}_t[  xR  ]'$ and $\mathbb{1}'$ we can get
$$
\mathbb{E}_t[  xR  ]' \bar \omega_t^* = \mu = -\lambda ~\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] -\gamma ~\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{1}
$$
and 
$$
\mathbb{1}' \bar \omega_t^* = 1 = -\lambda ~\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] - \gamma ~\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}
$$
Two equation two unknown, we can solve $\lambda^*$ and $\gamma^*$ by
$$
\begin{aligned}
-\lambda^* & = \frac{ \mu\cdot \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] }{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]\cdot\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - (\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ])^2 }, \\
-\gamma^* & =  \frac{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] -\mu\cdot \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]\cdot\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - (\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ])^2 }
\end{aligned}
$$
Thus, under the optimal portfolio weights, the minimal variance is 
$$
(\bar \omega_t' \Sigma_{xR} \bar \omega_t)^* =  \frac{ \mu^2\cdot \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - 2\mu \cdot \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] + \mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]\cdot\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - (\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ])^2 }. 
$$
The sharpe ratio is 
$$
\mathbb{SR}_t = \frac{\mu}{\sqrt{(\bar \omega_t' \Sigma_{xR} \bar \omega_t)^*}} = \left( \frac{    \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - 2\frac{1}{\mu }\cdot \mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] + \frac{1}{\mu^2 }\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]\cdot\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{1}  - (\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ])^2 } \right)^{-\frac{1}{2}}
$$
The maximizing sharpe ratio portfolio return is $$(\frac{1}{\mu})^* = \frac{\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] }{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}$$, thus
$$
\mathbb{E}_t[  xR_{max}  ] = \mathbb{E}_t[  xR  ]' \bar \omega_t^* = \frac{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] }
$$
thus
$$
  \bar \omega_t^* = \frac{ \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] }.
$$
The variance of maximum sharpe ratio portfolio is
$$
\mathbb{Var}_t[  xR_{max}  ] = \frac{ \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] }'   \Sigma_{xR} \frac{ \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] } =  \frac{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{(\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] )^2}
$$

For the investor, the portfolio weight is 

$$
\begin{aligned}
\bar \omega_{\gamma,t} & = \frac {\mathbb{Var}_t[  xR_{max}  ]}{\mathbb{E}_t[  xR_{max}  ]}  \Sigma_{xR }^{-1}\mathbb{E}_t[  xR   ] \\
& =  \frac{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}{(\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] )^2}  \frac {\mathbb{1}' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ] }{\mathbb{E}_t[  xR  ]' \Sigma_{xR}^{-1} \mathbb{E}_t[  xR  ]}  \Sigma_{xR }^{-1}\mathbb{E}_t[  xR   ] =  \bar \omega_t^*.
\end{aligned}
$$


###
Let us stack the excess return into a vector, and define 
$$
xR_{t+1} = [xR_{m,t+1},xR_{1,t+1}^H,...,xR_{J,t+1}^H]'
$$
The covariance matrix of this excess return vector is 
$$
\Sigma_{xR} =  diag~\{ \sigma^2_{m,t},\sigma^2_{\epsilon,1,t},...,\sigma^2_{\epsilon,J,t}     \},
$$
and the expected return is 
$$
\mathbb{E}_t[  xR  ] = [ \mu_{m,t}, \alpha_{1,t},..., \alpha_{J,t} ]'
$$

The maximum sharpe ratio portfolio weight is thus
$$
\bar \omega_{max,t}  =\frac{\Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR  ]}{\mathbb{1}' \Sigma_{xR,t}^{-1}\mathbb{E}_t[  xR  ]}
=\frac{[\frac{\mu_{m,t}}{\sigma^2_{m,t}}, \frac{\alpha_{1,t}}{\sigma^2_{\epsilon,1,t}},..., \frac{\alpha_{J,t} }{\sigma^2_{\epsilon,J,t}}]' }{\frac{\mu_{m,t}}{\sigma^2_{m,t}}+ \frac{\alpha_{1,t}}{\sigma^2_{\epsilon,1,t}}+...+ \frac{\alpha_{J,t} }{\sigma^2_{\epsilon,J,t}}}
$$
Thus, 
$$
\omega_{m,t} = \frac{    \mu_{m,t} / \sigma^2_{m,t} }{\mu_{m,t} / \sigma^2_{m,t}  + \sum_{k=1}^J  \alpha_{k,t} / \sigma^2_{\epsilon,k,t}   }
$$
and 
$$
\omega_{j,t} = \frac{   \alpha_{j,t} / \sigma^2_{\epsilon,j,t} }{\mu_{m,t} / \sigma^2_{m,t}  + \sum_{k=1}^J  \alpha_{k,t} / \sigma^2_{\epsilon,k,t}   }
$$

<!-- The expected return for maximum sharpe ratio portfolio is 
$$
\mathbb{E}_t[  xR_{max} ] =  \mathbb{E}_t[   \omega_{m,t} xR_{m,t+1} + \sum_j \omega_{j,t}^H xR^H_{j,t+1}   ] = \omega_{m,t} \mu_{m,t} + \alpha_{H,t}
$$
and the variance of that portfolio is 
$$
\mathbb{Var}_t[  xR_{max} ] = \omega_{m,t}^2 \sigma_{m,t}^2 + \sigma_{\epsilon,t}^2
$$ -->


The sharpe ratio square of market portfolio is $\mathbb{SR}[ xR_m]^2 = \frac{\mu_{m,t}^2}{\sigma_{m,t}^2}$, and the sharpe ratio square for the single hedge portfolio is 
$$
\begin{aligned}
\mathbb{SR}[ xR_{max}]^2 &=  \frac{[(1-\pi_{H,t} )\mu_{m,t} + \pi_{H,t} \alpha_{H,t}]^2}{(1-\pi_{H,t} )^2 \sigma_{m,t}^2 + \pi_{H,t}^2 \sigma^2_{\epsilon,t} } \\
 &= \frac{ (1-\pi_{H,t} )^2\mu_{m,t}^2 + \pi_{H,t}^2 \alpha_{H,t}^2 + 2  \pi_{H,t}(1-\pi_{H,t} )\mu_{m,t}  \alpha_{H,t}  }{(1-\pi_{H,t} )^2 \sigma_{m,t}^2 + \pi_{H,t}^2 \sigma^2_{\epsilon,t} }
\end{aligned}
$$

From equation 1.12, we have 
$$
\pi_{H,t} = \frac{\alpha_{H,t}/ \sigma_{\epsilon,t}^2}{\mu_{m,t}/\sigma^2_{m,t} + \alpha_{H,t}/ \sigma_{\epsilon,t}^2}, ~~1- \pi_{H,t} = \frac{\mu_{m,t}/\sigma^2_{m,t}}{\mu_{m,t}/\sigma^2_{m,t} + \alpha_{H,t}/ \sigma_{\epsilon,t}^2}, 
$$

Then, the sharpe ratio square for the single hedge portfolio is 
$$
\begin{aligned}
\mathbb{SR}[ xR_{max}]^2 &=  \frac{[(1-\pi_{H,t} )\mu_{m,t} + \pi_{H,t} \alpha_{H,t}]^2}{(1-\pi_{H,t} )^2 \sigma_{m,t}^2 + \pi_{H,t}^2 \sigma^2_{\epsilon,t} } \\
 &=  \frac{[\mu_{m,t}^2/\sigma^2_{m,t} + \alpha_{H,t}^2/ \sigma_{\epsilon,t}^2]^2 }{\mu_{m,t}^2/\sigma^2_{m,t} + \alpha_{H,t}^2/ \sigma_{\epsilon,t}^2}
\end{aligned} = \mu_{m,t}^2/\sigma^2_{m,t} + \alpha_{H,t}^2/ \sigma_{\epsilon,t}^2
$$

The difference between two sharpe ratio is 
$$ 
\mathbb{SR}[ xR_{max}]^2-\mathbb{SR}[ xR_m]^2  =\alpha_{H,t}^2/ \sigma_{\epsilon,t}^2.
$$
and thus
$$ 
\alpha_{H,t}/ \sigma_{\epsilon,t}=\sqrt{\mathbb{SR}[ xR_{max}]^2-\mathbb{SR}[ xR_m]^2   }.
$$

Reduced-form multifactor models are looking for high $\alpha_{H,t}/ \sigma_{\epsilon,t}$, which is equivalent to maximize the sharpe ratio of factors. And we know that the maximum sharpe ratio portfolios is SDF which prices all assets, so multifactor models are constructing a SDF that with higher sharpe ratio to price all assets. 



### 

**(ii) Regressions of each PC on Mkt-RF**

```{include} output/q1e_table_mkt.md
```

**(iii) Regressions of each PC on Mkt-RF, HML and SMB**

```{include} output/q1e_table_ff3.md
```
 
3-factor tries to explain the comovement of stock excess returns. They explains large parts of variations of first three components. The limitation is about economic meaning. Even though we can find factors that explains comovement, we can't learn from the factor about the economic meaning and any risk-return relations. 


## Question 2

### 

Subtract $\log W_t$ on both side of the equation (2.1), we have 
$$
\log \frac{V_t}{W_t} = \max_{C_t, \bar \omega_t} ~ (1-\delta) \cdot \log \frac{C_t}{W_t} + \frac{\delta}{1-\gamma} \log \mathbb{E}_t [(\frac{V_{t+1}}{W_{t+1} } \frac{W_{t+1}}{W_t})^{1-\gamma}]
$$

For notation simplicity, let me define 
$$
vw_t := \log \frac{V_t}{W_t}, ~~cw_t = \log \frac{C_t}{W_t}
$$

Plug in the log wealth growth $\log W_{t+1}/W_t = \log  R_{w,t+1} + \log (1-\exp (cw_t))$
$$
\begin{aligned}
 vw_t = \max_{cw_t, \bar \omega_t} ~ & (1-\delta) \cdot cw_t \\
& + \frac{\delta}{1-\gamma} \log \mathbb{E}_t [\exp \{  ( 1 -\gamma ) vw_{t+1} +( 1 -\gamma ) r_{w,t+1}  + ( 1 -\gamma ) \log (1-\exp  cw_t )   \} ]
\end{aligned}
$$


FOC w.r.t $cw_t$ we can get

$$
\begin{aligned}
0 =  & (1-\delta)   +  \delta  \mathbb{E}_t [\exp \{  ( 1 -\gamma ) vw_{t+1} +( 1 -\gamma ) r_{w,t+1}  + ( 1 -\gamma ) \log (1-\exp  cw_t )   \} ]^{-1} \\
& ~~~~ \mathbb{E}_t [\exp \{  ( 1 -\gamma ) vw_{t+1} +( 1 -\gamma ) r_{w,t+1}  + ( 1 -\gamma ) \log (1-\exp  cw_t )   \} \\
& ~~~~~~ (\partial_{cw} vw_{t+1} +  \frac{-\exp cw_t}{1-\exp cw_t}   )]
\end{aligned}
$$

Guess and verify: I guess $cw_t = \log (1-\delta)$  and thus $\partial_{cw} vw_{t+1} = \frac{\partial vw_{t+1}}{\partial cw_{t+1}} \frac {\partial cw_{t+1}} {\partial cw_{t }}=0 $ solves FOC, then verify
$$
\begin{aligned}
 &  (1-\delta)   + \delta \frac{-\exp cw_t}{1-\exp cw_t} \\
& +  \delta  \mathbb{E}_t [\exp \{  ( 1 -\gamma ) vw_{t+1} +( 1 -\gamma ) r_{w,t+1}  + ( 1 -\gamma ) \log (1-\exp  cw_t )   \} ]^{-1} \\
& ~~~~ \mathbb{E}_t [\exp \{  ( 1 -\gamma ) vw_{t+1} +( 1 -\gamma ) r_{w,t+1}  + ( 1 -\gamma ) \log (1-\exp  cw_t )   \} \partial_{cw} vw_{t+1}  ]  \\ 
&= 0
\end{aligned} 
$$
 

FOC w.r.t. $\bar \omega_t$:
$$
\begin{aligned}
& \delta \frac{\mathbb{E}_t [ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) r_{w,t+1} + (1-\gamma) \log (1-e^{cw_t}) \} \exp \{ - r_{w,t+1} \} \cdot xR_{t+1} ]}{\mathbb{E}_t [ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) r_{w,t+1} + (1-\gamma) \log (1-e^{cw_t}) \} ]} \\
& = 0
\end{aligned}
$$
where
$$
\begin{aligned}
\frac{\partial r_{w,t+1}}{\partial \bar \omega_t} & = \frac{\partial \log R_{w,t+1}}{\partial \bar \omega_t} = \frac{\partial \log (R_{o,t+1} + \bar \omega_t' xR_{t+1})}{\partial \bar \omega_t} \\
& = \frac{xR_{t+1}}{R_{o,t+1} + \bar \omega_t' xR_{t+1}} = \exp \{ xr_{t+1} - r_{w,t+1} \}
\end{aligned}
$$

Thus the SDF is written as:
$$
\begin{aligned}
m_{t+1} = & - \log \mathbb{E}_t [ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) r_{w,t+1} + (1-\gamma) \log (1-e^{cw_t}) \} ] \\
& + \log \delta \\
& + (1-\gamma) \cdot vw_{t+1} -\gamma r_{w,t+1} + (1-\gamma) \log (1-e^{cw_t})
\end{aligned}
$$

$$
\begin{aligned}
& \frac{C_t}{W_t} = 1-\delta, ~~ \log \frac{C_t}{W_t} = cw_t = \log (1-\delta), \\
& \log (1-e^{cw_t}) = \log \delta, ~~ \frac{-e^{cw_t}}{1-e^{cw_t}} = 1 - \frac{1}{\delta}
\end{aligned}
$$

<!-- Handwritten page 1, stops mid-expression (restarted on page 2):
$$
1 = \mathbb{E}_t[ \exp \{ m_{t+1} + r_{t+1} \} ] = \exp \{ \mathbb{E}_t[ m_{t+1} + r_{t+1} ] + \frac{1}{2} \mathbb{Var}_t( m_{t+1} + r_{t+1} ) \}
$$
$$
\mathbb{E}_t[ m_{t+1} + xr_{t+1} + r_{o,t+1} ] + \frac{1}{2} \mathbb{Var}_t( m_{t+1} + xr_{t+1} + r_{o,t+1} ) = 0
$$
$$
\mathbb{E}_t[ xr_{t+1} ] + \frac{1}{2} \mathbb{Var}_t(
$$ -->

$$
\mathbb{E}_t [ \exp \{ a_t - \gamma \cdot r_{w,t+1} - (\gamma-1) \cdot vw_{t+1} \} \cdot xR_{t+1} ] = 0
$$

Assume log returns and $vw$ are jointly normally distributed.
$$
\mathbb{E}_t [ \exp \{ a_t - \gamma \cdot r_{w,t+1} - (\gamma-1) \cdot vw_{t+1} \} (R_{j,t+1} - R_{o,t+1}) ] = 0
$$

(1)
$$
\begin{aligned}
\mathbb{E}_t[ m + r_j ] + \frac{1}{2} \mathbb{Var}_t( m + r_j ) = ~& \mathbb{E}_t[ m ] + \mathbb{E}_t[ r_j ] + \frac{1}{2} \mathbb{Var}_t( m ) + \frac{1}{2} \mathbb{Var}_t( r_j ) \\
& + \mathbb{Cov}_t( -\gamma \cdot r_w, r_j ) + \mathbb{Cov}_t( -(\gamma-1) vw, r_j )
\end{aligned}
$$

(2)
$$
\begin{aligned}
\mathbb{E}_t[ m + r_o ] + \frac{1}{2} \mathbb{Var}_t( m + r_o ) = ~& \mathbb{E}_t[ m ] + \mathbb{E}_t[ r_o ] + \frac{1}{2} \mathbb{Var}_t( m ) + \frac{1}{2} \mathbb{Var}_t( r_o ) \\
& + \mathbb{Cov}_t( -\gamma \cdot r_w, r_o ) + \mathbb{Cov}_t( -(\gamma-1) vw, r_o )
\end{aligned}
$$

$$
\begin{aligned}
\Rightarrow ~~ & \mathbb{E}_t[ r_j ] - \mathbb{E}_t[ r_o ] + \frac{1}{2} ( \mathbb{Var}_t( r_j ) - \mathbb{Var}_t( r_o ) ) \\
& = \gamma \cdot \mathbb{Cov}_t( r_w, r_j - r_o ) + (\gamma-1) \cdot \mathbb{Cov}_t( vw, r_j - r_o ).
\end{aligned}
$$

<!-- Handwritten page 2, below the ruled line (vector version, not continued):
$$
\mathbb{E}_t [ \exp \{ a_t - \gamma \cdot r_{w,t+1} - (\gamma-1) \cdot vw_{t+1} \} [ R_{t+1} - R_{o,t+1} \cdot \mathbb{1} ] ]
$$
$$
\mathbb{E}_t [ \exp \{ X \} ] = \exp \{ \mathbb{E}_t[X] + \frac{1}{2} \text{diag}( \mathbb{Var}_t(X) ) \}
$$ -->


###
Combine equation 2.5 with wealth portfolio approximation:

$$
\begin{aligned}
r_{w,t+1} \approx ~& r_{o,t+1} + \bar \omega_{w,t}' xr_{t+1} + 0.5 \bar \omega_{w,t}' \text{diag}( \Sigma_{xr,t} ) \\
& - \frac{1}{2} \bar \omega_{w,t}' \cdot \Sigma_{xr,t} \cdot \bar \omega_{w,t}
\end{aligned}
$$

$$
\begin{aligned}
& \mathbb{E}_t[ xr_j ] + 0.5 [ \mathbb{Var}_t( r_j ) - \mathbb{Var}_t( r_o ) ] \\
& = \gamma \cdot \mathbb{Cov}_t( r_w, xr_j ) + (\gamma-1) \mathbb{Cov}_t( vw, xr_j ).
\end{aligned}
$$
Let the SDF price itself, which means that $r_{w,t+1}$ prices $xr_j = xr_{w,t+1} $. 
<!-- Handwritten page 3, stops mid-expression:
(sketch of stacking the equation above over j into vectors: E_t[xr_j], 0.5 [ ] - Var_t(r_o) times a vector of ones, then two column vectors on the right-hand side; left blank)
$$
\mathbb{E}_t[ r_w ] + 0.5 ( \mathbb{Var}_t( r_w ) - \mathbb{Var}_t( r_o ) ) = \gamma ( r_w
$$ -->

$$
\begin{aligned}
\mathbb{E}_t[ xr_j ] &  = \mathbb{E}_t[ r_w ] - \mathbb{E}_t[ r_o ] \\
& = \bar \omega_{w,t}' \cdot \mathbb{E}_t[ xr ] + \frac{1}{2} \bar \omega_{w,t}' \cdot \text{diag}( \Sigma_{xr,t} ) - \frac{1}{2} \bar \omega_{w,t}' \cdot \Sigma_{xr,t} \cdot \bar \omega_{w,t}.
\end{aligned}
$$

$$
\begin{aligned}
0.5 ( \mathbb{Var}_t( r_w ) - \mathbb{Var}_t( r_o ) ) & = \frac{1}{2} ( \mathbb{Var}_t( r_o + \bar \omega_{w,t}' \cdot xr ) - \mathbb{Var}_t( r_o ) ) \\
& = \frac{1}{2} \bar \omega_{w,t}' \cdot \Sigma_{xr,t} \cdot \bar \omega_{w,t} + \bar \omega_{w,t}' \cdot \mathbb{Cov}_t( xr, r_o ).
\end{aligned}
$$

$$
\begin{aligned}
\gamma \cdot \mathbb{Cov}_t( r_w, xr_j ) & = \gamma \mathbb{Cov}_t( r_w, xr_w ) \\
& = \gamma \mathbb{Cov}_t( r_w, r_w - r_o ) = \gamma \mathbb{Cov}_t( r_w, r_w ) - \gamma \cdot \mathbb{Cov}_t( r_w, r_o ) \\
& = \gamma [ \mathbb{Var}_t( r_o ) + \bar \omega_{w,t}' \cdot \Sigma_{xr,t} \bar \omega_{w,t} + 2 \bar \omega_{w,t}' \mathbb{Cov}_t( xr, r_o ) \\
& ~~~~~~ - \mathbb{Var}_t( r_o ) - \bar \omega_{w,t}' \cdot \mathbb{Cov}_t( xr, r_o ) ] \\
& = \gamma \cdot [ \bar \omega_{w,t}' \Sigma_{xr,t} \cdot \bar \omega_{w,t} + \bar \omega_{w,t}' \cdot \mathbb{Cov}_t( xr, r_o ) ].
\end{aligned}
$$

$$
\begin{aligned}
(\gamma-1) \mathbb{Cov}_t( vw, xr_j ) & = (\gamma-1) \cdot \mathbb{Cov}_t( vw, xr_w ) \\
& = (\gamma-1) \cdot \bar \omega_{w,t}' \mathbb{Cov}_t( vw, xr )
\end{aligned}
$$

$$
\begin{aligned}
& \bar \omega_{w,t}' \left[ \mathbb{E}_t[ xr ] + \frac{1}{2} \text{diag}( \Sigma_{xr,t} ) + \mathbb{Cov}_t( xr, r_o ) \right] \\
& = \bar \omega_{w,t}' \left[ \gamma \cdot \Sigma_{xr,t} \cdot \bar \omega_{w,t} + \gamma \mathbb{Cov}_t( xr, r_o ) + (\gamma-1) \mathbb{Cov}_t( vw, xr ) \right].
\end{aligned}
$$

$$
\begin{aligned}
\Rightarrow ~~ \gamma \cdot \Sigma_{xr,t} \cdot \bar \omega_{w,t} = ~& \mathbb{E}_t[ xr ] + \frac{1}{2} \text{diag}( \Sigma_{xr,t} ) \\
& + (1-\gamma) \cdot \mathbb{Cov}_t( xr, r_o ) + (1-\gamma) \cdot \mathbb{Cov}_t( vw, xr )
\end{aligned}
$$

$$
\begin{aligned}
\bar \omega_{w,t} \approx ~& \frac{1}{\gamma} \cdot \Sigma_{xr,t}^{-1} \left[ \mathbb{E}_t[ xr ] + \frac{1}{2} \text{diag}( \Sigma_{xr,t} ) + (1-\gamma) \mathbb{Cov}_t( xr, r_o ) \right] \\
& + \frac{1}{\gamma} (1-\gamma) \Sigma_{xr,t}^{-1} \cdot \mathbb{Cov}_t( vw, xr )
\end{aligned}
$$

The first term is Myopic demand because it is the demand when we assume log utility. And the second term is the additional term besides the myopic demand, the product of assuming Epstein-Zin recursive utility, and it goes to zero when we set $\gamma =1 $. 

Assume $\gamma>1$, investor would hold less assets that have positive covariance between log value-wealth ratio and their excess returns. Thus, these assets' price go down and excess return go up in equilibrium.

###
Equation 2.5 is the portfolio choice, but equation 2.8 is pricing equation. In equation 2.5, we solves agent's portfolio choice problem, given the expected return and covariance matrices. In equation 2.8, we equate demand with supply, where in equilibrium agent's demand, the optimal portfolio weights, determines the equilibrium returns and prices. This is the conceptual difference. 

###

<!-- Handwritten page 4, first line of (2d), stops mid-expression:
$$
\mathbb{E}_t [ \exp \{ \frac{\gamma-1}{\delta} [ vw_t - \delta_0 ]
$$ -->

$$
cw_t^* = \log \left( \frac{C_t}{W_t} \right)^* = \log (1-\delta)
$$
Plug the optimal consumption wealth ratio back to the objective function with optimal portfolio weights, we have 
$$
\begin{aligned}
vw_t = ~& (1-\delta) \log (1-\delta) \\
& + \frac{\delta}{1-\gamma} \log \mathbb{E}_t [ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \cdot r_{w,t+1} + (1-\gamma) \log (1-e^{cw_t}) \} ] \\
= ~& \underbrace{(1-\delta) \log (1-\delta) + \delta \log \delta}_{\delta_0} \\
& + \frac{\delta}{1-\gamma} \log \mathbb{E}_t [ \exp \{ (1-\gamma) \cdot vw_{t+1} + (1-\gamma) \cdot r_{w,t+1} \} ]
\end{aligned}
$$

$$
\begin{aligned}
vw_t = ~& \delta_0 + \frac{\delta}{1-\gamma} \log \mathbb{E}_t [ \exp \{ (1-\gamma) \cdot vw_{t+1} + (1-\gamma) r_{w,t+1} \} ] \\
= ~& \delta_0 + \frac{\delta}{1-\gamma} \Big( \mathbb{E}_t [ (1-\gamma) vw + (1-\gamma) \cdot r_w ] \\
& ~~~~~~ + \frac{1}{2} \mathbb{Var}_t [ (1-\gamma) vw + (1-\gamma) \cdot r_w ] \Big) \\
= ~& \delta_0 + \delta \mathbb{E}_t[ vw ] + \delta \mathbb{E}_t[ r_w ] + \frac{\delta}{2} (1-\gamma) \left[ \mathbb{Var}_t( vw + r_w ) \right]
\end{aligned}
$$
where
$$
vw_{t+1} + r_{w,t+1} = \log \left( \frac{V_{t+1}}{W_{t+1}} \cdot \frac{W_{t+1}}{W_t} \right) = \log V_{t+1} - \log W_t.
$$
and thus
$$
\mathbb{Var}_t( vw + r_w ) = \mathbb{Var}_t( \log V_{t+1} ) = \mathbb{Var}_t( v ).
$$

The covariance between excess return and $r_w$ is the market risk factor in CAPM.
$N_E$ reflects investment opportunities, because when price goes down, the future expected return and $(\gamma-1)N_E$ goes up. For less risk averse investor with $\gamma<1$, the decrease in log value-wealth ratio is a good thing as the demand for investing in value-wealth portfolio increases. This is reflecting the quote from Buffett "Greedy when others are fearful" :). 
$N_V$ reflect the volatility change of future value function, which reflect future aggregate value risk.  

###

```{include} output/q2e_table.md
```


The SDF with News is 
$$
m_{t+1} = a_t - \gamma r_{w,t+1} - (\gamma-1) N_{E,t+1} - 0.5(\gamma-1)^2 N_{V,t+1}.
$$
In estimation we get $b_E$ is positive which means $\gamma-1>0$. $b_V$ should also be less than zero. 

## Question 3

###

Take FOC w.r.t. $C_t$:
$$
0 = C_t^{-\gamma} + \delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot \frac{\partial W_{t+1}}{\partial W_t} \cdot \frac{\partial W_t}{\partial C_t} \right]
$$

$$
\frac{\partial W_t}{\partial C_t} = -1, ~~~~ \frac{\partial W_{t+1}}{\partial W_t} = R_{w,t+1}, ~~~~ \therefore ~~ C_t^{-\gamma} = \delta ~ \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot R_{w,t+1} \right]
$$

Take FOC w.r.t. $W_t$:
$$
\frac{\partial V_t}{\partial W_t} = C_t^{1-\gamma} + \delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_t} \right] = C_t^{-\gamma}, ~~~~ \therefore ~~ \frac{\partial V_{t+1}}{\partial W_{t+1}} = C_{t+1}^{-\gamma}
$$

Take FOC w.r.t. $\bar \omega_t$:
$$
\delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot \frac{\partial W_{t+1}}{\partial \bar \omega_t} \right] = \delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot xR_{t+1} \right] \cdot (W_t - C_t) = 0.
$$

$$
\therefore ~~ 1 = \delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1} / \partial W_{t+1}}{C_t^{-\gamma}} \cdot R_{w,t+1} \right] = \mathbb{E}_t \left[ \delta \cdot \frac{C_{t+1}^{-\gamma}}{C_t^{-\gamma}} \cdot R_{w,t+1} \right].
$$

$$
0 = \mathbb{E}_t \left[ \delta \cdot \frac{C_{t+1}^{-\gamma}}{C_t^{-\gamma}} \cdot xR_{t+1} \right]
$$

$$
M_{t+1} = \delta \cdot \left( \frac{C_{t+1}}{C_t} \right)^{-\gamma}.
$$

Equating market weights with portfolio demand, one can get CCAPM. In representative investor world, the investor holds all assets. She sets the prices of assets to let expected return satisfies her optimal demand.

###

$$
m_{t+1} = \log M_{t+1} = \log \delta - \gamma \log \frac{C_{t+1}}{C_t} = \log \delta - \gamma \Delta c_{t+1}.
$$

$$
\begin{aligned}
& \mathbb{E}_t [ M_{t+1} \cdot R_{t+1} ] = \mathbb{E}_t [ \exp \{ m_{t+1} + r_{t+1} \} ] = 1, \\
& \mathbb{E}_t [ m_{t+1} + r_{t+1} ] + \frac{1}{2} \mathbb{Var}_t ( m_{t+1} + r_{t+1} ) = 0.
\end{aligned}
$$

(1) For risk-free rate, $1 = \mathbb{E}_t [ \exp \{ m_{t+1} + r_{f,t} \} ]$.
$$
\mathbb{E}_t [ m_{t+1} + r_{f,t} ] + \frac{1}{2} \mathbb{Var}_t ( m_{t+1} ) = \log \delta - \gamma ~ \mathbb{E}_t [ \Delta c ] + \frac{1}{2} \gamma^2 \cdot \mathbb{Var}_t [ \Delta c ] + r_{f,t} = 0.
$$

$$
\therefore ~~ r_{f,t} = - \log \delta + \gamma \cdot \mathbb{E}_t [ \Delta c ] - \frac{1}{2} \cdot \gamma^2 \cdot \mathbb{Var}_t [ \Delta c ]
$$

(2) For risky asset, $1 = \mathbb{E}_t [ e^{m_{t+1}} \cdot R_{e,t+1} ]$ implies that
$$
\begin{aligned}
& \mathbb{E}_t [ m_{t+1} + r_{e,t+1} ] + \frac{1}{2} \mathbb{Var}_t ( m_{t+1} + r_{e,t+1} ) \\
& = \log \delta - \gamma ~ \mathbb{E}_t [ \Delta c ] + \mathbb{E}_t [ r_e ] \\
& ~~~~ + \frac{1}{2} \gamma^2 \cdot \mathbb{Var}_t [ \Delta c ] + \frac{1}{2} \mathbb{Var}_t ( r_e ) + \mathbb{Cov}_t ( - \gamma \cdot \Delta c, xr_e ) = 0
\end{aligned}
$$

$$
\therefore ~~ \mathbb{E}_t [ r_e ] + \frac{1}{2} \mathbb{Var}_t ( r_e ) = - \log \delta + \gamma \cdot \mathbb{E}_t [ \Delta c ] - \frac{1}{2} \gamma^2 \cdot \mathbb{Var}_t [ \Delta c ] + \gamma \cdot \mathbb{Cov}_t ( \Delta c, xr_e )
$$

$$
\mathbb{E}_t [ r_e ] - r_{f,t} + \frac{1}{2} \mathbb{Var}_t ( r_e ) = \gamma \cdot \mathbb{Cov}_t ( \Delta c, xr_e ).
$$

$$
\mathbb{E}_t [ xr_e ] + \frac{1}{2} \mathbb{Var}_t ( xr_e ) = \gamma \cdot \mathbb{Cov}_t ( \Delta c, xr_e )
$$

where $\mathbb{Var}_t ( r_e ) = \mathbb{Var}_t ( xr_e )$, and $\mathbb{Cov}_t ( \Delta c, r_e ) = \mathbb{Cov}_t ( \Delta c, xr_e )$.

Explanation:

- $\delta$ is discount factor, $\delta$ increases with lower interest rate.
- $\gamma \cdot \mathbb{E}_t [ \Delta c ]$ reflects economic growth. Higher economic growth leads to higher interest rate.
- $-0.5 \cdot \gamma^2 \cdot \mathbb{Var}_t [ \Delta c ]$ reflects the volatility of economic growth. Volatility growth lowers interest rate.
- Higher $\gamma$ leads to higher risk aversion, thus lower prices and higher expected return. High $\mathbb{Cov}_t ( \Delta c, xr_e )$ is high risk.

Equity Premium Puzzle means equation 3.7 cannot explain high risk premium, as the volatility of $\Delta c$ and $\mathbb{Cov} ( \Delta c, xr_e )$ is very low, it requires very high $\gamma$ to explain the risk premium.

In this canonical CCAPM, the equity premium volatility is bounded by the $\gamma \cdot \mathbb{Cov} ( \Delta c, xr_e )$, when equity premium is positive. As the covariance between $\Delta c$ and $xr_e$ is very low, one needs gigantic risk aversion $\gamma$ to explain the high $\mathbb{Var} ( xr_e )$.

###

Both $DR_f$ and $DR_e$ are greater than zero when $\gamma>0$ and $0<\ell <1$. Higher disaster size $\ell$ and higher disaster probability $\pi$ will induce higher $DR_f$ and $DR_e$. 
Higher  $DR_f $ will drive down the risk free rate, as  people are panic about future disaster so they try to save to hedge the disaster, holding more safe assets, drive up price of safe asset and drive down risk free rate. 
At the same time, people would less prefer risky asset, thus increases the risk premium of risky asset. 

###

I like everything in log term, so I didn't follow the notation in slides.

Let $\log \frac{V_t}{W_t} =: vw_t$, $\log \frac{C_t}{W_t} =: cw_t$, $\log R_{w,t+1} = r_{w,t+1}$; we have the budget constraint:
$$
\log \frac{W_{t+1}}{W_t} = \log (1-e^{cw_t}) + r_{w,t+1}
$$

The maximization problem becomes:
$$
\begin{aligned}
vw_t = ~& \max_{cw_t, \bar \omega_t} ~ \frac{1}{1-\frac{1}{\psi}} \log \Big[ (1-\delta) \exp \{ (1-\frac{1}{\psi}) cw_t \} \\
& + \delta ~ \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \right]^{\frac{1-\frac{1}{\psi}}{1-\gamma}} \Big]
\end{aligned}
$$

FOC w.r.t. $cw_t$
$$
\begin{aligned}
0 = ~& (1-\delta)(1-\frac{1}{\psi}) \exp \{ (1-\frac{1}{\psi}) cw_t \} + \delta (1-\frac{1}{\psi}) \frac{1}{1-\gamma} ~ \mathbb{E}_t [ \exp \{ ... \} ]^{\frac{\gamma-\frac{1}{\psi}}{1-\gamma}} \\
& \cdot \mathbb{E}_t \left[ \exp \{ ... \} \left[ (1-\gamma) \frac{-e^{cw_t}}{1-e^{cw_t}} + (1-\gamma) \frac{\partial vw_{t+1}}{\partial cw_t} \right] \right]
\end{aligned}
$$

Rewrite it clearly
$$
\begin{aligned}
0 = ~& (1-\delta) \cdot \exp \{ (1-\frac{1}{\psi}) cw_t \} \\
& + \delta \frac{1}{1-\gamma} \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \right]^{\frac{1-\frac{1}{\psi}}{1-\gamma} - 1} \\
& ~~~~ \cdot \mathbb{E}_t \Big[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \\
& ~~~~~~~~ \left[ (1-\gamma) \frac{-e^{cw_t}}{1-e^{cw_t}} + (1-\gamma) \cdot \frac{\partial vw_{t+1}}{\partial cw_{t+1}} \cdot \frac{\partial cw_{t+1}}{\partial cw_t} \right] \Big]
\end{aligned}
$$

At optimal $cw_t$, $\bar \omega_t$, we have
$$
\begin{aligned}
& \exp \{ (1-\frac{1}{\psi}) vw_t \} - (1-\delta) \exp \{ (1-\frac{1}{\psi}) cw_t \} \\
& = \delta \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \right]^{\frac{1-\frac{1}{\psi}}{1-\gamma}}.
\end{aligned}
$$

Observe two equations, we have
$$
\begin{aligned}
0 = ~& (1-\delta) \exp \{ (1-\frac{1}{\psi}) \cdot cw_t \} \\
& + \left[ \exp \{ (1-\frac{1}{\psi}) vw_t \} - (1-\delta) \exp \{ (1-\frac{1}{\psi}) cw_t \} \right] \frac{- \exp \{ cw_t \}}{1 - \exp \{ cw_t \}}.
\end{aligned}
$$

$$
(1-\delta) \exp \{ (1-\frac{1}{\psi}) \cdot cw_t \} = \exp \{ (1-\frac{1}{\psi}) vw_t + cw_t \}.
$$

$$
\log (1-\delta) - \frac{1}{\psi} cw_t = (1-\frac{1}{\psi}) vw_t.
$$

$$
\therefore ~~ cw_t = \psi \cdot \log (1-\delta) + (1-\psi) \cdot vw_t.
$$

$$
cw_t + \psi vw_t = vw_t + \psi \log (1-\delta)
$$

FOC w.r.t. $C_t$ is
$$
\begin{aligned}
& (1-\delta) \exp \{ (1-\frac{1}{\psi}) cw_t \} \\
& = \delta ~ \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \right]^{\frac{\gamma-\frac{1}{\psi}}{1-\gamma}} \\
& ~~~~ \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \cdot \frac{e^{cw_t}}{1-e^{cw_t}} \right]
\end{aligned}
$$

$$
\begin{aligned}
& \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \\
& = \exp \{ (1-\gamma) \log \frac{V_{t+1}}{W_t} \} = \exp \{ (1-\gamma) \log \left( \frac{V_{t+1}}{C_{t+1}} \cdot \frac{C_{t+1}}{C_t} \cdot \frac{C_t}{W_t} \right) \} \\
& = \exp \{ (1-\gamma) vc_{t+1} + (1-\gamma) \Delta c_{t+1} + (1-\gamma) \cdot cw_t \}
\end{aligned}
$$

$$
\begin{aligned}
\therefore ~~ 1 = ~& \frac{\delta}{1-\delta} \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vc_{t+1} + (1-\gamma) \Delta c_{t+1} + (1-\gamma) \cdot cw_t \} \right]^{\frac{\gamma-\frac{1}{\psi}}{1-\gamma}} \\
& \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} \} \cdot R_{w,t+1}^{1-\gamma} \cdot (1-e^{cw_t})^{1-\gamma} \cdot \frac{\exp \{ cw_t - (1-\frac{1}{\psi}) cw_t \}}{1-e^{cw_t}} \right]
\end{aligned}
$$

$$
\begin{aligned}
1 = ~& \frac{\delta}{1-\delta} \mathbb{E}_t \left[ \exp \{ (1-\gamma) vc_{t+1} + (1-\gamma) \Delta c_{t+1} + (1-\gamma) cw_t \} \right]^{\frac{\gamma-\frac{1}{\psi}}{1-\gamma}} \\
& \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + \frac{1}{\psi} cw_t - \gamma \log (1-e^{cw_t}) \} R_{w,t+1}^{1-\gamma} \right]
\end{aligned}
$$

the last term is equal to
$$
\begin{aligned}
& \mathbb{E}_t \left[ \exp \{ vw_{t+1} + \frac{1}{\psi} cw_t - \gamma [ vw_{t+1} + \log (1-e^{cw_t}) + r_{w,t+1} ] \} \cdot R_{w,t+1} \right] \\
& = \mathbb{E}_t \left[ \exp \{ vw_{t+1} + \frac{1}{\psi} cw_t - \gamma \cdot cw_t - \gamma vc_{t+1} - \gamma \Delta c_{t+1} \} R_{w,t+1} \right]
\end{aligned}
$$

$$
\begin{aligned}
vw_{t+1} & = \log \frac{V_{t+1}}{W_{t+1}} = \log \frac{V_{t+1}}{C_{t+1}} \cdot \frac{C_{t+1}}{W_{t+1}} = vc_{t+1} + cw_{t+1} \\
vw_{t+1} & = \frac{1}{\psi} ( \psi ~ vw_{t+1} ) = \psi \left[ \frac{1}{\psi} cw_{t+1} + vw_{t+1} - \log (1-\delta) \right] \\
\therefore ~~ vw_{t+1} + \frac{1}{\psi} cw_{t+1} & = \frac{1}{\psi} vw_{t+1} + \log (1-\delta). \\
vw_{t+1} & = \frac{1}{\psi} vw_{t+1} + \log (1-\delta) - \frac{1}{\psi} cw_{t+1} = \frac{1}{\psi} vc_{t+1} + \log (1-\delta)
\end{aligned}
$$

$$
\begin{aligned}
& = \mathbb{E}_t \left[ \exp \{ \frac{1}{\psi} vc_{t+1} + \log (1-\delta) + (\frac{1}{\psi} - \gamma) cw_t - \gamma \cdot vc_{t+1} - \gamma \cdot \Delta c_{t+1} \} R_{w,t+1} \right] \\
& = \mathbb{E}_t \Big[ \exp \{ \log (1-\delta) + (\frac{1}{\psi} - \gamma) [ \psi \log (1-\delta) + (1-\psi) vw_t ] \} \\
& ~~~~~~~~ \cdot \exp \{ -(\gamma - \frac{1}{\psi}) vc_{t+1} - \gamma \cdot \Delta c_{t+1} \} R_{w,t+1} \Big].
\end{aligned}
$$

$$
\therefore ~~ m_{t+1} = a_t^{(vc)} - \gamma \cdot \Delta c_{t+1} - (\gamma - \frac{1}{\psi}) \cdot vc_{t+1}
$$

FOC w.r.t. $\bar \omega_t$, I get
$$
\begin{aligned}
& \delta ~ \mathbb{E}_t [ \exp \{ ... \} ]^{\frac{1-\frac{1}{\psi}}{1-\gamma} - 1} \\
& \cdot \mathbb{E}_t \left[ \exp \{ (1-\gamma) vw_{t+1} + (1-\gamma) \log (1-e^{cw_t}) + (1-\gamma) r_{w,t+1} \} \cdot \frac{xR_{t+1}}{R_{o,t+1} + \bar \omega_t' xR_{t+1}} \right] \\
& = 0.
\end{aligned}
$$

$$
\mathbb{E}_t [ \exp \{ m_{t+1} \} \cdot xR_{t+1} ] = 0
$$

The Epstein-Zin introduces $(\gamma - \frac{1}{\psi}) \mathbb{Cov}_t(vc, xr_e)$ to the risk premium. The changes in the expectation of consumption growth $N_{\Delta c,t}$ is counter-cyclical, which means it has positive covariance with risk premium, thus increase the risk premium.

###

$$
V_t = \max_{C_t, \bar \omega_t} ~ \left( \frac{C_t - H_t}{C_t} \right)^{1-\gamma} \cdot \frac{C_t^{1-\gamma}}{1-\gamma} + \delta \cdot \mathbb{E}_t [ V_{t+1} ]
$$

FOC w.r.t. $C_t$:
$$
\begin{aligned}
& C_t^{-\gamma} \cdot S_t^{1-\gamma} + C_t^{-\gamma} \cdot ( S_t^{-\gamma} - S_t^{1-\gamma} ) + \delta \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot \frac{\partial W_{t+1}}{\partial C_t} \right] = 0, \\
& C_t^{-\gamma} \cdot S_t^{-\gamma} + \delta \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot ( - R_{w,t+1} ) \right] = 0.
\end{aligned}
$$
where
$$
\frac{\partial S_t}{\partial C_t} = \frac{\partial}{\partial C_t} \left( 1 - \frac{H_t}{C_t} \right) = \frac{H_t}{C_t^2} = \frac{1}{C_t} \cdot (1 - S_t), ~~~~ \frac{\partial S_t^{1-\gamma}}{\partial C_t} = (1-\gamma) S_t^{-\gamma} \cdot \frac{1}{C_t} (1 - S_t)
$$

By Envelope Theorem: at the optimal consumption
$$
\begin{aligned}
\frac{\partial V_t}{\partial W_t} = ~& \frac{\partial C_t}{\partial W_t} \cdot C_t^{-\gamma} \cdot S_t^{-\gamma} + \frac{\partial C_t}{\partial W_t} \cdot \delta \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot \frac{\partial W_{t+1}}{\partial C_t} \right] \\
& + \delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot \frac{\partial W_{t+1}}{\partial W_t} \right] \\
= ~& \delta \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} R_{w,t+1} \right].
\end{aligned}
$$

Combine FOC and Envelope theorem, we have $\frac{\partial V_t}{\partial W_t} = C_t^{-\gamma} \cdot S_t^{-\gamma}$, and
$$
C_t^{-\gamma} \cdot S_t^{-\gamma} = \mathbb{E}_t [ \delta \cdot C_{t+1}^{-\gamma} \cdot S_{t+1}^{-\gamma} \cdot R_{w,t+1} ]
$$

$$
\mathbb{E}_t \left[ \delta \cdot \left( \frac{C_{t+1}}{C_t} \cdot \frac{S_{t+1}}{S_t} \right)^{-\gamma} \cdot R_{w,t+1} \right] = 1, ~~ \therefore ~ M_{t+1} = \delta \cdot \left( \frac{C_{t+1}}{C_t} \cdot \frac{S_{t+1}}{S_t} \right)^{-\gamma}
$$

FOC w.r.t. $\bar \omega_t$, we can get
$$
\begin{aligned}
& \delta \cdot \mathbb{E}_t \left[ \frac{\partial V_{t+1}}{\partial W_{t+1}} \cdot (W_t - C_t) ~ xR_{t+1} \right] = 0, \\
\therefore ~ & \mathbb{E}_t \left[ \delta \cdot \left( \frac{C_{t+1}}{C_t} \cdot \frac{S_{t+1}}{S_t} \right)^{-\gamma} \cdot xR_{t+1} \right] = 0.
\end{aligned}
$$

$$
\log M_{t+1} = m_{t+1} = \log \delta - \gamma \tilde{\Delta c}_{t+1} - \gamma \cdot \Delta s_{t+1}
$$

$$
\begin{aligned}
\Delta s_{t+1} = ~& \log S_{t+1} - \log S_t = s_{t+1} - s_t \\
= ~& (1-\phi) \cdot \bar s - (1-\phi) s_t + \phi s_t - \phi s_t + \lambda(s_t) \cdot \tilde{\Delta c}_{t+1} \\
= ~& (1-\phi) \cdot (\bar s - s_t) + \lambda(s_t) \cdot \tilde{\Delta c}_{t+1}
\end{aligned}
$$

$$
\begin{aligned}
\therefore ~ m_{t+1} = ~& \log \delta - \gamma (1-\phi)(\bar s - s_t) - \gamma \cdot \tilde{\Delta c}_{t+1} - \gamma \cdot \lambda(s_t) \cdot \tilde{\Delta c}_{t+1} \\
= ~& a_t^{(CC)} - \gamma (1 + \lambda(s_t)) \cdot \tilde{\Delta c}_{t+1}
\end{aligned}
$$

$\gamma_t$ introduces time varying risk aversion, thus introduce more volatility, as the risk premium
$$
\gamma_t \cdot \mathbb{Cov}_t(\Delta c, xr_e)
$$
the conditional risk premium depends on $\gamma_t$, and $\gamma_t$ is time varying. Thus, the unconditional risk premium volatility increases.


## Question 4

###

```{include} output/q4a_summary.md
```

```{figure} output/q4a_pd.png
:label: fig-q4a-pd
:width: 80%

$PD(s)$ against $S = e^s$ (monthly dividends; divide by 12 for the price relative to annual dividends).
```

###

```{include} output/q4b_summary.md
```

```{figure} output/q4b_er.png
:label: fig-q4b-er
:width: 80%

Expected log equity return $\mathbb{E}r_e(s)$ and risk-free rate $r_f$ against $S = e^s$, both multiplied by 12.
```

###

```{include} output/q4c_table.md
```
