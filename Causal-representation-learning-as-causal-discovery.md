# Causal representation learning as causal discovery

This document highlights directions in causal representation learning in the context of causal discovery.  

Causal representation learning is a broad area, encompassing many types of data.  In dodiscover, the focus is on multivariate set of data that lives naturally in a Pandas DataFrame, in which rows correspond to sample observations and columns to variables.

In many cases learning a representation is in service of a downstream goal like prediction.  To that end, some libraries treat the representation as a low-level artifact and secondary abstraction.  In constrast, dodiscovery treats the representation as a primary abstraction and provides an API for manipulating, visualizing and using representations with other tasks.

### Causal discovery algorithms that learn latent variables

A key problem with causal discovery workflows is that they typically assume latent variables are absent.  This is in sharp contrast to other workflows for applied causal inference which generally emphasize robust of the inference to latent confounders.  This priority focuses on causal discovery algorithms that return graphs with nodes corresponding to latent variables.

A major missing piece of this literature is the learning of high-level variables from low-level variables in a manner that is consistent with interventions.

Pending issues:

* [Implement GIN](https://github.com/py-why/dodiscover/issues/1)
* [Implement a latent tree algorithm](https://github.com/py-why/dodiscover/issues/new)
