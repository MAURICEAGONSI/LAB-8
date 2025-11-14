# LAB8-ADDEDUM-HOMEWORK 8

MAURICE AGONSI

 load("C:/Users/MAURICE AGONSI/Downloads/ACS_2021_couples (11).RData")
> # fix each variable you want in your regression
> # this example is for a small version, 
> # he_more_than_10yrs_than_her ~ educ_hs + educ_somecoll + educ_college + educ_advdeg + AGE + State_factor
> 
> # you can change this part, depending on your analysis
> dat_use <- trad_data
> 
> dat_use$State_factor <- as.factor(dat_use$STATEFIP)
> 
> d_y_varb <- data.frame(model.matrix(~ dat_use$he_more_than_10yrs_than_her)) 
> 
> d_educ_hs <- data.frame(model.matrix(~ dat_use$educ_hs))
> d_educ_somecoll <- data.frame(model.matrix(~ dat_use$educ_somecoll))
> d_educ_college <- data.frame(model.matrix(~ dat_use$educ_college))
> d_educ_advdeg <- data.frame(model.matrix(~ dat_use$educ_advdeg))
> d_age <- data.frame(model.matrix(~ dat_use$AGE))
> d_State <- data.frame(model.matrix(~ dat_use$State_factor)) # which is big!
> 
> 
> 
> sum( colSums(d_State) == 0) # should be zero
[1] 0
> 
> # There are better ways to code this, but this should be more robust than your other choices
> 
> dat_for_analysis_sub <- data.frame(
+   d_y_varb[,2], # need [] since model. The matrix includes the intercept term
+   d_educ_hs[,2],
+   d_educ_somecoll[,2],
+   d_educ_college[,2],
+   d_educ_advdeg[,2],
+   d_age[,2],
+   d_State[,2:length(d_State)] ) # this last term is why model.matrix 
> 
> 
> # this is just about me being anal-retentive, see the difference in names(dat_for_analysis_sub) before and after running this bit
> names(dat_for_analysis_sub)
 [1] "d_y_varb...2."                            "d_educ_hs...2."                          
 [3] "d_educ_somecoll...2."                     "d_educ_college...2."                     
 [5] "d_educ_advdeg...2."                       "d_age...2."                              
 [7] "dat_use.State_factorAlaska"               "dat_use.State_factorArizona"             
 [9] "dat_use.State_factorArkansas"             "dat_use.State_factorCalifornia"          
[11] "dat_use.State_factorColorado"             "dat_use.State_factorConnecticut"         
[13] "dat_use.State_factorDelaware"             "dat_use.State_factorDistrict.of.Columbia"
[15] "dat_use.State_factorFlorida"              "dat_use.State_factorGeorgia"             
[17] "dat_use.State_factorHawaii"               "dat_use.State_factorIdaho"               
[19] "dat_use.State_factorIllinois"             "dat_use.State_factorIndiana"             
[21] "dat_use.State_factorIowa"                 "dat_use.State_factorKansas"              
[23] "dat_use.State_factorKentucky"             "dat_use.State_factorLouisiana"           
[25] "dat_use.State_factorMaine"                "dat_use.State_factorMaryland"            
[27] "dat_use.State_factorMassachusetts"        "dat_use.State_factorMichigan"            
[29] "dat_use.State_factorMinnesota"            "dat_use.State_factorMississippi"         
[31] "dat_use.State_factorMissouri"             "dat_use.State_factorMontana"             
[33] "dat_use.State_factorNebraska"             "dat_use.State_factorNevada"              
[35] "dat_use.State_factorNew.Hampshire"        "dat_use.State_factorNew.Jersey"          
[37] "dat_use.State_factorNew.Mexico"           "dat_use.State_factorNew.York"            
[39] "dat_use.State_factorNorth.Carolina"       "dat_use.State_factorNorth.Dakota"        
[41] "dat_use.State_factorOhio"                 "dat_use.State_factorOklahoma"            
[43] "dat_use.State_factorOregon"               "dat_use.State_factorPennsylvania"        
[45] "dat_use.State_factorRhode.Island"         "dat_use.State_factorSouth.Carolina"      
[47] "dat_use.State_factorSouth.Dakota"         "dat_use.State_factorTennessee"           
[49] "dat_use.State_factorTexas"                "dat_use.State_factorUtah"                
[51] "dat_use.State_factorVermont"              "dat_use.State_factorVirginia"            
[53] "dat_use.State_factorWashington"           "dat_use.State_factorWest.Virginia"       
[55] "dat_use.State_factorWisconsin"            "dat_use.State_factorWyoming"             
> names(dat_for_analysis_sub) <- sub("dat_use.","",names(dat_for_analysis_sub)) # drops each repetition of dat_use with some regexp foo 
> names(dat_for_analysis_sub) <- sub("factor","",names(dat_for_analysis_sub)) # drops each repetition of factor
> 
> names(dat_for_analysis_sub)[1] <- "he_more_than_10yrs_than_her"
> names(dat_for_analysis_sub)[2:5] <- c("HS","SomeColl","College","AdvDeg")
> names(dat_for_analysis_sub)[6] <- "Age"
> 
> names(dat_for_analysis_sub)
 [1] "he_more_than_10yrs_than_her" "HS"                          "SomeColl"                   
 [4] "College"                     "AdvDeg"                      "Age"                        
 [7] "State_Alaska"                "State_Arizona"               "State_Arkansas"             
[10] "State_California"            "State_Colorado"              "State_Connecticut"          
[13] "State_Delaware"              "State_District.of.Columbia"  "State_Florida"              
[16] "State_Georgia"               "State_Hawaii"                "State_Idaho"                
[19] "State_Illinois"              "State_Indiana"               "State_Iowa"                 
[22] "State_Kansas"                "State_Kentucky"              "State_Louisiana"            
[25] "State_Maine"                 "State_Maryland"              "State_Massachusetts"        
[28] "State_Michigan"              "State_Minnesota"             "State_Mississippi"          
[31] "State_Missouri"              "State_Montana"               "State_Nebraska"             
[34] "State_Nevada"                "State_New.Hampshire         "State_New.Jersey"           
[37] "State_New.Mexico            "State_New.York              "State_North.Carolina"       
[40] "State_North.Dakota"          "State_Ohio"                  "State_Oklahoma"             
[43] "State_Oregon"                "State_Pennsylvania"          "State_Rhode.Island"         
[46] "State_South.Carolina        "State_South.Dakota          "State_Tennessee"            
[49] "State_Texas"                 "State_Utah"                  "State_Vermont"              
[52] "State_Virginia"              "State_Washington"            "State_West.Virginia"        
[55] "State_Wisconsin"             "State_Wyoming"              
> 
> 
> require("standardize")
Loading required package: standardize

> set.seed(654321)
> NN <- length(dat_for_analysis_sub$he_more_than_10yrs_than_her)
> 
> restrict_1 <- (runif(NN) < 0.1) # use 10% as training data, ordinarily this would be much bigger but start small
> summary(restrict_1) # you should understand wtf this variable is for
   Mode   FALSE    TRUE 
logical  371004   41271 
> dat_train <- subset(dat_for_analysis_sub, restrict_1)
> dat_test <- subset(dat_for_analysis_sub, !restrict_1)
> 
> # again check this below, should be zero
> sum( colSums(dat_train) == 0)
[1] 0
> 
> 
> formula_sobj <- reformulate( names(dat_for_analysis_sub[2:length(dat_for_analysis_sub)]), response = "he_more_than_10yrs_than_her")
> 
> sobj <- standardize(formula_sobj, dat_train, family = binomial) # standardized object
> 
> s_dat_test <- predict(sobj, dat_test)
> 
> 
> # OLS linear probability model
> model_lpm1 <- lm(sobj$formula, data = sobj$data)
> summary(model_lpm1)

Call:
lm(formula = sobj$formula, data = sobj$data)

Residuals:
     Min       1Q   Median       3Q      Max 
-0.20996 -0.10010 -0.07242 -0.04458  1.01033 

Coefficients:
                              Estimate Std. Error t value Pr(>|t|)    
(Intercept)                  0.4092959  0.2609240   1.569 0.116739    
HS1                         -0.0146071  0.0028039  -5.210 1.90e-07 ***
SomeColl1                   -0.0217524  0.0029384  -7.403 1.36e-13 ***
College1                    -0.0347593  0.0029105 -11.943  < 2e-16 ***
AdvDeg1                     -0.0354658  0.0030673 -11.563  < 2e-16 ***
Age                         -0.0285082  0.0013440 -21.211  < 2e-16 ***
State_Alaska1                0.0119174  0.0171095   0.697 0.486095    
State_Arizona1               0.0141134  0.0068851   2.050 0.040386 *  
State_Arkansas1              0.0109167  0.0086325   1.265 0.206021    
State_California1            0.0192334  0.0056618   3.397 0.000682 ***
State_Colorado1              0.0052628  0.0073381   0.717 0.473263    
State_Connecticut1           0.0073475  0.0083999   0.875 0.381735    
State_Delaware1             -0.0040048  0.0127472  -0.314 0.753392    
State_District.of.Columbia1 -0.0107841  0.0173610  -0.621 0.534492    
State_Florida1               0.0203488  0.0059019   3.448 0.000566 ***
State_Georgia1               0.0075768  0.0065821   1.151 0.249692    
State_Hawaii1                0.0306216  0.0116036   2.639 0.008319 ** 
State_Idaho1                -0.0090508  0.0103142  -0.878 0.380211    
State_Illinois1             -0.0002226  0.0062485  -0.036 0.971580    
State_Indiana1               0.0020777  0.0069120   0.301 0.763725    
State_Iowa1                 -0.0001462  0.0084577  -0.017 0.986210    
State_Kansas1               -0.0030706  0.0085594  -0.359 0.719789    
State_Kentucky1             -0.0042352  0.0077903  -0.544 0.586683    
State_Louisiana1             0.0090321  0.0080964   1.116 0.264609    
State_Maine1                 0.0280422  0.0106911   2.623 0.008720 ** 
State_Maryland1              0.0257531  0.0072019   3.576 0.000349 ***
State_Massachusetts1         0.0119277  0.0069641   1.713 0.086770.  
State_Michigan1             -0.0025213  0.0064738  -0.389 0.696935    
State_Minnesota1             0.0006311  0.0071391   0.088 0.929561    
State_Mississippi1           0.0230349  0.0091951   2.505 0.012245 *  
State_Missouri1              0.0036282  0.0071716   0.506 0.612916    
State_Montana1              -0.0121922  0.0117993  -1.033 0.301469    
State_Nebraska1             -0.0007477  0.0098140  -0.076 0.939267    
State_Nevada1                0.0122328  0.0090047   1.358 0.174314    
State_New.Hampshire1         0.0169407  0.0109756   1.543 0.122722    
State_New.Jersey1            0.0106628  0.0065351   1.632 0.102764    
State_New.Mexico1            0.0186302  0.0104510   1.783 0.074655.  
State_New.York1              0.0205331  0.0059551   3.448 0.000565 ***
State_North.Carolina1        0.0047805  0.0064816   0.738 0.460793    
State_North.Dakota1          0.0014322  0.0136390   0.105 0.916370    
State_Ohio1                  0.0028229  0.0062778   0.450 0.652952    
State_Oklahoma1              0.0146463  0.0081863   1.789 0.073601.  
State_Oregon1                0.0148307  0.0078031   1.901 0.057360.  
State_Pennsylvania1         -0.0018774  0.0062172  -0.302 0.762683    
State_Rhode.Island1          0.0254940  0.0135378   1.883 0.059684.  
State_South.Carolina1        0.0051894  0.0074730   0.694 0.487422    
State_South.Dakota1         -0.0005083  0.0139008  -0.037 0.970831    
State_Tennessee1             0.0035397  0.0071305   0.496 0.619601    
State_Texas1                 0.0099140  0.0058048   1.708 0.087663.  
State_Utah1                 -0.0097429  0.0084618  -1.151 0.249575    
State_Vermont1               0.0079682  0.0161826   0.492 0.622442    
State_Virginia1              0.0188395  0.0065857   2.861 0.004229 ** 
State_Washington1            0.0118774  0.0067057   1.771 0.076527.  
State_West.Virginia1         0.0163457  0.0101397   1.612 0.106959    
State_Wisconsin1             0.0067043  0.0070236   0.955 0.339816    
State_Wyoming1               0.0142580  0.0169974   0.839 0.401566    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 0.2682 on 41215 degrees of freedom
Multiple R-squared:  0.01915,	Adjusted R-squared:  0.01784 
F-statistic: 14.63 on 55 and 41215 DF,  p-value: < 2.2e-16

> pred_vals_lpm <- predict(model_lpm1, s_dat_test)
There were 50 or more warnings (use warnings() to see the first 50)
> pred_model_lpm1 <- (pred_vals_lpm > mean(pred_vals_lpm))
> table(pred = pred_model_lpm1, true = dat_test$he_more_than_10yrs_than_her )
       true
pred         0      1
  FALSE 180258  10881
  TRUE  161192  18673
> 
> # logit 
> model_logit1 <- glm(sobj$formula, family = binomial, data = sobj$data)
> summary(model_logit1)

Call:
glm(formula = sobj$formula, family = binomial, data = sobj$data)

Coefficients:
                              Estimate Std. Error z value Pr(>|z|)    
(Intercept)                  1.9545006  4.0872599   0.478 0.632513    
HS1                         -0.1438283  0.0327823  -4.387 1.15e-05 ***
SomeColl1                   -0.2362341  0.0351636  -6.718 1.84e-11 ***
College1                    -0.4258548  0.0361652 -11.775  < 2e-16 ***
AdvDeg1                     -0.4365363  0.0393323 -11.099  < 2e-16 ***
Age                         -0.3893559  0.0187984 -20.712  < 2e-16 ***
State_Alaska1                0.1787690  0.2312613   0.773 0.439512    
State_Arizona1               0.2030364  0.1014632   2.001 0.045383 *  
State_Arkansas1              0.1660322  0.1238501   1.341 0.180054    
State_California1            0.2687588  0.0867377   3.099 0.001945 ** 
State_Colorado1              0.0813803  0.1122999   0.725 0.468655    
State_Connecticut1           0.1222448  0.1265172   0.966 0.333929    
State_Delaware1             -0.1173235  0.2259745  -0.519 0.603629    
State_District.of.Columbia1 -0.2934870  0.3689848  -0.795 0.426386    
State_Florida1               0.2878684  0.0895119   3.216 0.001300 ** 
State_Georgia1               0.1243323  0.0998617   1.245 0.213115    
State_Hawaii1                0.3977836  0.1462631   2.720 0.006535 ** 
State_Idaho1                -0.1813787  0.1824207  -0.994 0.320083    
State_Illinois1             -0.0003949  0.0981778  -0.004 0.996791    
State_Indiana1               0.0401360  0.1060328   0.379 0.705041    
State_Iowa1                 -0.0001361  0.1315692  -0.001 0.999174    
State_Kansas1               -0.0638346  0.1400912  -0.456 0.648631    
State_Kentucky1             -0.0665633  0.1247428  -0.534 0.593616    
State_Louisiana1             0.1443556  0.1190715   1.212 0.225381    
State_Maine1                 0.3824692  0.1410292   2.712 0.006688 ** 
State_Maryland1              0.3489702  0.1019426   3.423 0.000619 ***
State_Massachusetts1         0.1861784  0.1042973   1.785 0.074249.  
State_Michigan1             -0.0521382  0.1038507  -0.502 0.615633    
State_Minnesota1             0.0084732  0.1129539   0.075 0.940203    
State_Mississippi1           0.3094829  0.1238432   2.499 0.012455 *  
State_Missouri1              0.0625904  0.1097933   0.570 0.568627    
State_Montana1              -0.2674936  0.2246583  -1.191 0.233784    
State_Nebraska1             -0.0110369  0.1542021  -0.072 0.942941    
State_Nevada1                0.1839071  0.1262723   1.456 0.145273    
State_New.Hampshire1         0.2512016  0.1527934   1.644 0.100164    
State_New.Jersey1            0.1670401  0.0987064   1.692 0.090590.  
State_New.Mexico1            0.2647980  0.1426383   1.856 0.063392.  
State_New.York1              0.2901317  0.0898688   3.228 0.001245 ** 
State_North.Carolina1        0.0754574  0.1002349   0.753 0.451567    
State_North.Dakota1          0.0253433  0.2130756   0.119 0.905322    
State_Ohio1                  0.0520156  0.0973554   0.534 0.593144    
State_Oklahoma1              0.2065832  0.1154619   1.789 0.073584.  
State_Oregon1                0.2187615  0.1118728   1.955 0.050530.  
State_Pennsylvania1         -0.0337059  0.0986827  -0.342 0.732683    
State_Rhode.Island1          0.3379355  0.1705682   1.981 0.047565 *  
State_South.Carolina1        0.0824559  0.1144565   0.720 0.471271    
State_South.Dakota1         -0.0179841  0.2269772  -0.079 0.936847    
State_Tennessee1             0.0591003  0.1089935   0.542 0.587655    
State_Texas1                 0.1567345  0.0891727   1.758 0.078807.  
State_Utah1                 -0.1877842  0.1444526  -1.300 0.193611    
State_Vermont1               0.1109741  0.2474120   0.449 0.653764    
State_Virginia1              0.2689818  0.0970749   2.771 0.005591 ** 
State_Washington1            0.1781471  0.1002250   1.777 0.075491.  
State_West.Virginia1         0.2382223  0.1401746   1.699 0.089231.  
State_Wisconsin1             0.1118747  0.1067436   1.048 0.294606    
State_Wyoming1               0.2104501  0.2308189   0.912 0.361898    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

    Null deviance: 22929  on 41270  degrees of freedom
Residual deviance: 22144  on 41215  degrees of freedom
AIC: 22256

Number of Fisher Scoring iterations: 5

> pred_vals <- predict(model_logit1, s_dat_test, type = "response")
There were 50 or more warnings (use warnings() to see the first 50)
> pred_model_logit1 <- (pred_vals > mean(pred_vals) )
> table(pred = pred_model_logit1, true = dat_test$he_more_than_10yrs_than_her )
       true
pred         0      1
  FALSE 205410  12897
  TRUE  136040  16657

My biggest takeaway:
The logit model performs significantly better than the LPM in predicting whether the male partner is 10 years or older.

But the ironic thing is: The threshold is the main driver of poor performance for both models.
Using the mean predicted value (~0.09) means nearly every case above ~9% gets classified as TRUE.
