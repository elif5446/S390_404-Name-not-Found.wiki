If you are developing a machine learning or deep learning-based solution, you should adjust your
report as follows:
1. In the architecture section, the experiment design should be discussed. In particular, you will
explain your process for data collection, data validation, data/noise cleaning. You will provide your
machine/deep learning network architecture diagram and discuss about the deep learning design
patterns you applied. You will list the machine learning algorithms that will be used. If these
algorithms are available in libraries, I expect a discussion of alternative libraries and a justification
about why specific libraries were selected.
2. For the implementation, you will commit in your repository the code you developed for processing
the data, the code you developed for training and testing the machine learning model, and your
training and testing datasets.
3. In the testing section, you will present all your experiment results. For example, you might have
different configuration parameters for the machine learning algorithms or different training/testing
datasets that produce different results. To measure the performance of any machine learning
algorithm, you must have labelled data points (both positive and negative cases) that will be used
to train and test the model. Typically, the performance of a model is measured with metrics, such
as precision, recall, F-measure.
4. In the defect tracking, code review, and refactoring sections, you will include the bug
reporting/fixing, code reviewing, and refactoring activities you performed on the machine learning
code you implemented. Even if your code is in the form of R or Python scripts, there is still a lot of
space to improve its quality.
5. In the quality measurements section, you will include the metrics reported by Linters and static
analysis tools for your machine learning code. To the best of my knowledge SonarQube supports
Python.
6. For the User interface design section, if you will have a user interface you can still create mockups.
If your solution is intended to be used as an API or service, in this section you will discuss about
your API design instead (explain how it meets the user needs, provide snippets to show your API
usage scenarios).