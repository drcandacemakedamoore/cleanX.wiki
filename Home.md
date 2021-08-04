Welcome to the cleanX wiki!

cleanX is a Python library that began to help people do data cleaning and preparation of large sets of radiology images. Functions for exploratory data analysis, data cleaning, normalization, and augmentation are included. One of the modules (data_processing) can be applied to tabular data whether it be in a csv, json, or other formats, for other purposes as well.
The library began in April 2021. 

The library hopes to help overcome certain misunderstandings between medical professionals, data analysts, and engineers. For example,
engineers often do not understand that you can not augment medical images in certain ways, as you would the image of a cat,
without the resulting image taking on a different clinical meaning. On the other hand, many medical professionals lack coding skills.
While using the library obviously requires code, it turns some complex code maneuvers into single functions, or in the lingo 'high-level APIs' and in many cases also implements classes to ease implementing the functionality. 

In order to make the library even more useful, we are working on a no-code workflow in addition to adding functions. Whatever your level of coding you can contribute to cleanX, and there are more details about that [here][https://github.com/drcandacemakedamoore/cleanX/blob/main/CONTRIBUTING.md](here).


For a demo of a possible workflow with code go to the workflow_demo folder and examine the notebook within. The demo workflow is implemented without classes so data analysts and people with limited coding skills can use it. For more advanced programmers who would want to implement a workflow many times, classes are provided. 

The project has a conda based version. Documentation is best to build on command. Please see the notes [here](https://github.com/drcandacemakedamoore/cleanX/blob/main/CONTRIBUTING.md)

If you have ideas or comments on the library you can open a ticket and/or email (doctormakeda@gmail.com).

