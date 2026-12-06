## **Phase 1 – Set up your coding environment**

- Create a shared GitHub repository.
    
- Make an initial commit to GitHub.
    
- Check that everyone can clone the repository and run a notebook.

## **Phase 2 – Understand your Numerai dataset**

Data exploration

Before building models, you need to understand exactly what you're working with.
    
- Identify your input features (X).
    
- Identify your target variable (y).
    
- Establish whether your task is regression or classification.
    
- Check the number of rows and columns.
    
- Check the data types.
    
- Identify missing values.
    
- Identify duplicate rows.
    
- Calculate descriptive statistics.
    
- Visualise the distribution of important features.
    
- Investigate correlations between features.
    
- Investigate correlations between features and the target.
    
- Identify any unnecessary columns.
    

**Something particularly important for Numerai:** Check whether your dataset contains an `era` column. Numerai datasets commonly organise observations into eras. If yours does, you should investigate how to split your data by era rather than randomly mixing observations across training and validation sets.

This is important because you don't want information from the future leaking into your training process.

## **Phase 3 – Data preprocessing**

Preparing the data

- Decide how to handle missing values.
    
- Remove unnecessary columns.
    
- Handle duplicate observations if relevant.
    
- Decide whether feature scaling is necessary.
    
- Investigate whether feature selection would help.
    
- Decide how to split your dataset into training, validation and testing sets.
    
- Ensure there is no data leakage.
    
- Save or document the processed dataset.
    
- Make sure all team members can reproduce the preprocessing steps.
    

Keep a record of the decisions you make here. You will need to explain them in your final report.

## **Phase 4 – Build your machine learning models**

Main implementation

Your coursework requires at least two AI techniques taught in the module.

I'd suggest starting with these two

**Model 1: Decision Tree**

- Relatively straightforward to implement.
    
- Can identify relationships between features and the target.
    
- Useful as an initial model.
    
- Can help you understand which features influence predictions.

**Model 2: Random Forest**

- Combines multiple decision trees.
    
- Can capture more complex relationships.
    
- Allows comparison with a single decision tree.
    
- Provides feature importance estimates.

**Model 3: Neural Network**

**Model 4: Light BGM**

Your implementation checklist:

- Establish a simple baseline model.
    
- Train your decision tree.
    
- Evaluate its performance.
    
- Experiment with different parameters.
    
- Train your random forest.
    
- Evaluate its performance.
    
- Experiment with different parameters.
    
- Compare the two models.
    
- Record the results of each experiment.
    
- Investigate why one model performs better than another.
    

One thing to remember: Numerai targets may be continuous, so don't automatically assume you're doing classification. Check the target definition and choose the appropriate regression or classification versions of your models.

## **Phase 5 – Evaluate and compare your results**

Evaluation

- Calculate appropriate performance metrics.
    
- Compare training and validation performance.
    
- Investigate possible overfitting.
    
- Create graphs comparing the models.
    
- Investigate prediction errors.
    
- Test different model parameters.
    
- Repeat experiments with different random seeds where appropriate.
    
- Identify which model performs best.
    
- Explain why you think it performs better.
    
- Save your final results and visualisations.
    

For regression, metrics might include MAE, MSE and RMSE. For classification, you might use accuracy, precision, recall and F1-score.

Choose metrics that make sense for your actual prediction task.

## **Phase 6 – Finalise your implementation**

- Check that all notebooks run from beginning to end.
    
- Remove unnecessary code and debugging outputs.
    
- Add comments explaining important code sections.
    
- Reference any reused code.
    
- Ensure your GitHub revision history shows contributions from all team members.
    
- Merge all completed branches into `main`.
    
- Update your README.
    
- Check that another team member can reproduce your results.
    
- Make sure the final code matches the methodology described in your report.