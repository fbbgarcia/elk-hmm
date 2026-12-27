# Hidden Markov Models for Elk Movement

Franchesca Garcia and Nicole Yee

December 15, 2026

## Introduction

In this analysis, we fit hidden Markov models on elk movement data in order to understand the underlying behavior. The data include between 159 and 218 daily northing and easting coordinates for each of four elk in Canada, tracked by GPS. The observed elk locations and paths are shown below. Each location is also described by its distance to water in meters (Morales et al.). We want to analyze these data in order to identify distinct patterns in the elk’s movement.

<img src="track_map.png">

## Methods

We fit a two-state hidden Markov model where the observed movements are dependent on latent behavioral states using the moveHMM package (v1.12; Michelot et al., 2016). We first convert the coordinate data into series of step lengths and turning angles. Step length is the Euclidean distance in kilometers between two consecutive observed locations. Turning angle is the change of direction in radians. We specify a Gamma mixture distribution for step length and a von Mises distribution for turning angle, each with parameters conditional on the behavioral state. That is, at latent state 𝑗, step length follows a Gamma distribution with parameters 𝛼𝑗 and 𝛽𝑗. The Gamma distribution ensures that step lengths are non-negative, and we include a point mass at zero to account for the possibility that an elk does not move across days. At latent state 𝑗, turning angle follows a von Mises distribution with mean 𝓂𝑗 and concentration 𝜅𝑗. The von Mises distribution describes circular data such as angles.

We fit another two-state hidden Markov model including distance to water as a covariate. The model specifications remain the same otherwise, but the transition probabilities now depend on this distance through a multinomial logit link.

## Results

The average daily step length when an elk is in the first state, state 1, is 0.37 kilometers, given that it moved. The probability that an elk in this state does not move between two days is 0.002. The average daily step length when an elk is in the second state, state 2, is 3.25 kilometers, given that it moved. The probability that an elk in this state does not move between two days is 0.0000003. Thus, an elk tends to move further in state 2 than in state 1, and almost always moves some distance regardless of the state it is in.

The average daily turning angle when an elk is in state 1 is -3 radians, or 171.89 degrees clockwise. This indicates low directional persistence in state 1. The average daily turning angle when an elk is in state 2 is 0.037 radians, or 1.72 degrees counterclockwise. This indicates high directional persistence in state 2. Thus, an elk tends to move in a more consistent direction in state 2 compared to state 1.

In the long run, an elk spends 69% of its time in state 1 and 31% of its time in state 2. When in state 1, it is expected to remain there for 11.3 days before transitioning to state 2. When in state 2, it is expected to remain there for 5 days before transitioning to state 1.

Based on the patterns in step length and turning angle, we believe that the latent states are consistent with foraging and traveling behaviors. While we do not have a ground truth to compare against, we can still speculate based on the behavioral context. We believe state 1 to represent foraging behavior, where the elk do not move far and turn around a lot, as if exploring their surroundings. We believe state 2 to represent traveling behavior, where the elk move far in a straight line, as if moving towards some destination.

When we incorporate distance to water into the model, we learn that elk are more likely to forage, or less likely to travel, when they are further from water. This is evident in the long-run probabilities of each behavioral state across distances from water, as shown in Figure 2. A one-meter increase in distance to water is associated with a multiplicative change of 0.69 in the odds of transitioning from foraging to traveling, or a multiplicative change of 2.88 in the odds of transitioning from traveling to foraging.

<img src="stat_probs.png">

## References

Morales, J.M., Haydon, D.T., Frair, J., Holsinger, K.E. and Fryxell, J.M. (2004), EXTRACTING 		MORE OUT OF RELOCATION DATA: BUILDING MOVEMENT MODELS AS 			MIXTURES OF RANDOM WALKS. Ecology, 85: 2436-2445. 
https://doi.org/10.1890/03-0269

Michelot T, Langrock R, Patterson TA (2016). “moveHMM: an R package for the 			statistical modelling of animal movement data using hidden Markov models.” 		Methods in Ecology and Evolution. doi:10.1111/2041-210X.12578. 
https://doi.org/10.1111/2041-210X.12578.


