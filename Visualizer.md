# Deployment
Visualizer is implemented with python as a Jupyter notebook. Here, we describe how the tool can be utilized from the AEGIS platform.

## STEP 1 - Installation
The latest version of Visualizer is available by default in every newly created project. Older projects might not have the latest version. In this case, one should first [download](https://www.github.com/aegisbigdata/visualizer) it. Then, upload the Visualizer.ipynb file into Jupyter from the corresponding menu, as seen in figure below

![Upload Notebook](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/9.PNG)

## STEP 2 - Open the notebook
The notebook can be opened by selecting the **AEGIS Tools** section and then click on the **Visualizer** tile. 

![Visualizer Startup](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/10.png)

Once it has been loaded, you will see the following:

![Visualizer Initial State](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/1.PNG)

This is the initial state. All code cells are hidden by using the [hide code plugin](https://github.com/kirbs-/hide_code) and also all output has been cleared.

## STEP 3 - Initialize the notebook
In order to initialize the notebook, make sure the first cell is selected by clicking on it and either click on the "Run" button from the top Jupyter menu, or press `ctrl + enter`.

## STEP 4 - Working with the visualizer
Now that everything is set, the first widget that appears is something like a file picker, where a user can navigate between the files stored in the current project and open a desired one. Note that currently only CSV files are supported.

![File Picker](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/2.PNG)

Once a file is open, a small preview in tabular format will be shown

![File Preview](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/3.PNG)

Afterwards, a list with the available visualization types will be displayed. Pick a desired type and click on the **Apply** button.

![Visualization Types](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/4.PNG)

For every visualization type, a widget with various options depending on the type will be opened. Fill mandatory fields with the desired values and then click on the **Visualize** button.

![Parameters](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/5.PNG)

Pay attention to the parameter called **Position**. This actually refers to the position on the dashboard that we would like to place the chart to. If you notice in the previous picture, there are five empty cells in the end of the notebook. Those act as placeholders for the dashboard. Currently only up to five different charts at the same time are supported, but this can be easily extended. The dashboard can contain several charts from the same dataset or even from different ones. When a new dataset is openned, previous charts are not deleted.

A sample chart that appears after filling the necessary options can be seen below.

![Sample Scatter Plot](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/7.PNG)

## STEP 5 - Cleaning up

When you have completed your work with the visualizer, it is highly recommended to clear all the output, so you can do a fresh start without any leftovers the next time. This can be achieved from Jupyter's top menu. Choose **Cell -> All Output -> Clear**

![Clear Output](https://github.com/aegisbigdata/documentation/blob/master/tutorials/visualizer_screenshots/8.PNG)

# API
No API is available, since visualizer is actually a Jupyter notebook.