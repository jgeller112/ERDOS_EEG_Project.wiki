  
We identified the following actionable insights:

**1) In evaluating patients, integrate machine learning prediction with subjective assessment.**

Using our model it is theoretically possible to gauge alcohol use without subjective assessment. A more advanced model could be able to detect even early stages of alcoholism. So should we still ask patients whether they drink or not? They could be embarrassed and not tell the truth, or the whole truth. The problem of patients not being forthcoming with their doctors is a problem that goes well beyond alcoholism. But the best approach would be to combine an ML predictive model with a subjective assessment - so, both asking the patient about alcohol use (or abuse) and running a model on EEG data. In general, a ML methodology should be used with caution, since there is always the possibility of false-positive or false-negative. A discrepancy does not necessarily mean that the patient is lying. 

**2) Be open to using data that do not have a clear physiological equivalent**

This actionable insight has a broader scope: it is important to take into consideration a wide range of variables even though it may be difficult to make sense of some of them. For example, in our case, considering the correlation matrix between all the channels’ mean frequencies for an alcoholic patient and for a healthy control and comparing them revealed stark differences. The correlation scores between some channels were picked as the most salient features by our model. But what is the physiological meaning of a correlation matrix? This process illustrates the well-known principle that bad models may make good predictions, leading us to the third actionable insight:

**3) Don’t be satisfied with good predictions and a black-box approach, but keep digging.**

While we came up with a satisfying predictive model, that should not be the end of our efforts, but we should keep looking for differences that can shed light on the physiological processes in play. For example, a decrease in the Delta EEG band may indicate some issues with the alcoholic patients’ executive capabilities. Is this decrease a function of individual differences, such as the amount of time the patient has been drinking?