Setup Instructions and Notes

Setup Instructions

1\. Environment  
   \- Used Google Colab .  
   \- Installed required packages:  
     pip install pandas numpy matplotlib seaborn python-docx reportlab

2\. Folder structure on Google Drive  
   \- Created folder: MyDrive/ds\_UmeHabibba  
   \- Inside it subfolders were created:  
     MyDrive/ds\_UmeHabibba/csv\_files  
     MyDrive/ds\_UmeHabibba/outputs

3\. Placed the input files  
   \- Copied these CSV files to:  
     MyDrive/ds\_UmeHabibba/csv\_files/  
   \- Required files:  
     historical\_data.csv  
     fear\_greed\_index.csv

4\. Opened the notebook  
   \- Opened ds\_assignment.ipynb in Google Colab.

5\. Run notebook  
   \- In Colab: Runtime \-\> Run all  
   \- The notebook:  
     a) Loaded data from csv\_files  
     b) Cleaned and merged datasets  
     c) Produced analysis outputs and saved to outputs/  
     d) Generated ds\_report.pdf and added to MyDrive/ds\_UmeHabibba/

6\. Checked outputs  
   \- After the notebook finishes, confirmed files in:  
     MyDrive/ds\_UmeHabibba/outputs/  
   \- Expected files include charts (png) and CSV summaries.

Notes

1\. File names and paths  
   \- Made sure folder and file names match exactly (case sensitive in code).  
   \- If the notebook uses a different path, update output\_dir variable at top of the notebook.

2\. Re-running  
   \- To refresh outputs, re-ran the notebook after deleting or emptying the outputs/ folder.  
   \- The notebook recreated all outputs.

3\. Reproducibility  
   \- Used "Runtime \-\> Restart and run all" in Colab after mounting Drive to ensure a clean run.  
   \- Kept  the csv\_files folder unchanged to reproduce the same analysis.

