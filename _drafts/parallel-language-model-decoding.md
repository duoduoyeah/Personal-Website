---
layout: post
title: "Parallel Language Model Decoding"
---

The Inital point we try to make the Language Model generate more than 1 token per time, should not because there are Flow Matching Model in CV area and we analogy to the Language Generation task, but should because we find that there are clues in the current ar model that the model itself has the ability to predict the future tokens.

There are two means stuff:

1. do normal ar model has pre-schedule for the tokens of later position? If so, how far can it pre-schedule? a sentence far or directly to the end?
2. what block-diffusion like parallel model could give out at one specific step?
