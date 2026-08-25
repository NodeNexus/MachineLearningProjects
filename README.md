# Machine learning practicals

Nine practicals and one capstone project, from the first look at a dataset to a tuned model. All of them run.

**[Project page](https://nodenexus.github.io/MachineLearningProjects/)**

[![Machine learning practicals, shown in its browser demo](https://nodenexus.github.io/MachineLearningProjects/preview.png)](https://nodenexus.github.io/MachineLearningProjects/)

## What it does

- One notebook per topic, each with its dataset beside it.
- Shows every step: looking at the data, preparing it, training, and measuring on data the model has not seen.
- Says when a good number is misleading, for example 96.6% accuracy that finds no failures at all.

## Run it

1. Get the code:
   ```bash
   git clone https://github.com/NodeNexus/MachineLearningProjects.git
   cd MachineLearningProjects
   pip install -r requirements.txt
   jupyter lab
   ```
2. Open a notebook and run it from top to bottom. Practical 6 also needs `pip install tensorflow`.

## The notebooks

| Notebook | Topic | Result |
|---|---|---|
| [Practical 1](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac1/PRAC1.ipynb) | First look at the Titanic passengers | charts of age, class and fare |
| [Practical 2](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac2/PRAC2.ipynb) | Linear regression on US house prices | one input against five |
| [Practical 3](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac3/PRAC3.ipynb) | Find-S and Candidate Elimination | both written by hand |
| [Practical 4](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac4/prac4.ipynb) | Decision tree on the quality of red wine | tree, ROC and learning curves |
| [Practical 5](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac5/Prac5.ipynb) | KNN on diabetes data | 74.5% with K = 19; predicting the BMI reaches R² 0.26 |
| [Practical 6](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac6/PRAC6.ipynb) | Neural network on wheat seeds | 92.9% on 42 test seeds |
| [Practical 7](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac7/PRAC7.ipynb) | Naive Bayes on raisins | 82.8% |
| [Practical 8](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac8/PRAC8.ipynb) | Support vector machines on machine failures | linear: 96.6% accuracy but no failure found; RBF finds 20.6% of them |
| [Practical 9](https://github.com/NodeNexus/MachineLearningProjects/blob/main/Prac9/prac9.ipynb) | K-Means and hierarchical clustering of wholesale customers | 3 groups, silhouette 0.548 |
| [ColorVision](https://github.com/NodeNexus/MachineLearningProjects/blob/main/ColorVision/ColorVision_ML_Presentation.ipynb) | Capstone: 32 colours from a TCS34725 sensor | decision tree about 98% on 11,092 readings |

## Tested

All notebooks except Practical 6 were run from top to bottom in December 2026 with Python 3.12. Practical 6 needs TensorFlow and shows its saved results.

## Good to know

- ColorVision: brightness alone already gives 90.1%, and the colour channels without it only 17.1%. Each colour was recorded in its own light, so the model mostly learned the light. New recordings under equal light would be the next step.
- The datasets come from public sources and keep their own licences.

## Licence

[MIT](LICENSE)
