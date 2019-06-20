# Jupyter version Deployment

The Algorithm Execution Container is implemented with Python 3.6 as a Jupyter notebook. Here, we describe how the tool can be utilized from the AEGIS platform.

## STEP 1 - Install the notebook (optional)

> Note that in the final AEGIS version the Algorithm Execution Container is by default loaded in every new project. So step #1 is optional in case a user chooses not to fire up the existing notebook.

If the Algorithm Execution Container notebook does not already exist in a specific project , one should first [download](https://github.com/aegisbigdata/AlgorithmContainer) it in its JSON description. 

Once downloaded, one should import the .PYJSON file to an empty Jupyter notebook (by selecting the "Import Note" option). 

![](https://github.com/aegisbigdata/documentation/blob/master/tutorials/algorithm-execution-container-screenshots/Fig.1.png)

Once this is done, a new "AEGIS" notebook is created in your project's folder.

## STEP 2 - Open and initialize the notebook
Open the downloaded 'AEC notebook'. Select and run the first paragraph of the notebook. An initialisation button (labelled 'Initialise') should appear as an output of the paragraph's execution.
Press the initialisation button and wait for the following paragraphs to run. You can monitor the kernel state shown in the upper right part of the notebook to know when the execution is finished.
Once all paragraphs have finished running, you should see the main AEC UI, which includes four tabs.


# API
No API is available, since the Algorithm Execution Container is a Zeppelin notebook.



***



# Deprecated Zeppelin version Deployment

The Algorithm Execution Container is implemented with Python 2.7 as a Zeppelin notebook. Here, we describe how the tool can be utilized from the AEGIS platform.

## STEP 1 - Install the notebook

If the Algorithm Execution Container Zeppelin notebook does not already exist in a specific project, one should first [download](https://github.com/aegisbigdata/AlgorithmContainer) it in its JSON description. 

Once downloaded, one should import the .JSON file to an empty Zeppelin notebook (by selecting the "Import Note" option). 

![](https://github.com/aegisbigdata/documentation/blob/master/tutorials/algorithm-execution-container-screenshots/Fig.1.png)

Once this is done, a new "AEGIS" notebook is created in your project's folder.

## STEP 2 - Create a DataSet folder
You need to create a dataset folder with public permissions in your AEGIS project, in order for the AEC to be able to export its results there.

## STEP 3 - Open the notebook
Open the notebook by clicking at the new "AEGIS" notebook that has appeared in your Notebook's folder in the AEGIS platform.

## STEP 4 - Select the spark interpret
By clicking the Settings icon (gear) in the top right of the notebook, you are able to drag the spark interpreter as the first to be triggered.
![](https://github.com/aegisbigdata/documentation/blob/master/tutorials/algorithm-execution-container-screenshots/Fig.2.png)

## STEP 5 - Initialise the NoteBook (only once)
For the initialisation of the notebook, run the paragraph called "Algorithm Initialisation"
![](https://github.com/aegisbigdata/documentation/blob/master/tutorials/algorithm-execution-container-screenshots/Fig.3.png)

# API
No API is available, since the Algorithm Execution Container is a Zeppelin notebook.