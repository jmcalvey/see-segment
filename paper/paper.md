---
title: 'Integrating StackGP into SEE-Segment'
authors:
  - name: James McAlvey
    affiliation: '1'
affiliations:
  - name: Michigan State University
    index: 1
---

# Summary

SEE-Segment (Simple Evolutionary Exploration) is a Python library that uses evolutionary algorithms to identify effective image segmentation routines. This project investigates replacing the core GP library in SEE, deap, with StackGP to improve the maintainability, usability, and efficiency of the existing software.

# Statement of need

Image segmentation is an important part of many scientific image analysis workflows. However, manually identifying an appropriate segmentation algorithm and optimizing its parameters can be time-consuming. SEE-Segment automates this process, reducing the amount of time researchers need to spend developing customized segmentation workflows.

# State of the field

The existing implementation of SEE-Segment uses deap, a tree-based genetic programming library. This implementation is effective but becoming outdated. StackGP offers an alternative, stack-based, library that uses stack-based genetic programming. It has previously been used for symbolic regression and this project explores extending its application to image segmentation.

# Software design

The example implementation I developed uses wrappers so the existing SEE segmentors and fitness function can be used with StackGP and evaluates the resulting segmentation masks against a ground truth mask This allows us to investigate StackGP without rewriting the existing segmentation algorithms.

An initial benchmark showed that the old implementation with DEAP was substantially faster than the new implementation with StackGP, with runtimes of roughly 30 seconds versus 8 minutes, respectively. Fitness varied between runs but both implementations consistently produced visually similar segmentation masks. Because the difference in runtime is so significant, I suspect that there is either an issue with the current implementation or an optimization that SEE uses that we haven't implemented with StackGP.

# Research impact

This implementation (StackGP/SegmentationGPModelDemo.ipynb) demonstrates the feasibility of using StackGP in an evolutionary segmentation workflow. This example notebook provides a starting point for future developers to reproduce and extend this work. Future work will focus on identifying performance bottlenecks, implementing pre- and post-processors, defining a grammar, and eventually will hopefully culminate in fully integrating StackGP into SEE-Segment.

# Project evolution and lessons learned

My initial goal was to fully replace DEAP with StackGP. However, as the semester progressed, I realized that modifying an existing software library was significantly more difficult than I had anticipated, so I adjusted my goal to developing a functional example notebook. Meeting with Nate helped me better understand StackGP and how it could be adapted to our project. Throughout the semester there were various in class modules that helped me develop skills that were then put to use in this project.

## Modeling Intro

In the modeling intro module I learned about turning scripts into functions and functions into libraries. Modular coding will make it easier to isolate and replace individual components of SEE-Segment. This will also be helpful if we eventually implement an option to switch between different genetic programming libraries without duplicating code.

## Analytical Modeling

Through the analytical modeling assignment I gained valuable hands on experience with StackGP. I learned how to set up the genetic programming process and explored how changing its parameters affected the outputs. It was also beneficial for me in understanding how genetic programming could be applied to both symbolic regression and image segmentation.

## Physical Modeling

This module was particularly interesting to me because I did FEM simulations during a previous internship. An important step before trusting a physical model is validating its results against experimental observations. Similarly, I can evaluate my segmentation workflow by comparing its outputs to ground truth segmentations.

## Data-Driven Modeling

Module 4 Reflection: Across the array tasks, everything was the same except for the search seed. This ensured that each task used the same training data while exploring the search space differently. The selected pipeline achieved a balanced accuracy of 1.000 on the held-out test set. Ranking pipelines by their final test scores would have resulted in data leakage.

To reproduce this workflow, a future teammate would need the labeled input data, run JSONs, and array summary, which contains the search parameters and software versions.

I think the hardest part of this workflow was robustness, as many TPOT iterations failed due to mismatches between preprocessors and classifiers. Although the workflow continued running and produced good results, these failed iterations reduced how much of the search space we covered. This is also relevant to my research project, where the efficiency of the genetic programming search is an important consideration.

# AI usage disclosure

Generative AI, primarily ChatGPT, was used to assist with code development, debugging, documentation, and editing this manuscript.

# Acknowledgements

I would like to thank Dirk Colbry for his guidance and code review, Nathan Haut for his assistance with StackGP and for providing an example notebook, and the Michigan State University VIP program for providing the opportunity to work on this project.

# References

SEE-Segment. https://github.com/see-insight/see-segment

StackGP. https://github.com/hoolagans/StackGP