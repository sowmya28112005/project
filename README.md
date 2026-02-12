1.Project Title
Semantic File Organizer System (SEFS)

2.Description
The Semantic File Organizer System (SEFS) is an intelligent file management tool that automatically organizes files based on their content. 
Instead of manually sorting files into folders, the system reads the file content, understands its meaning using Natural Language Processing (NLP), and groups similar files together.
The system uses TF-IDF (Term Frequency–Inverse Document Frequency) to extract semantic features from text and applies clustering techniques to automatically create meaningful folders.
This helps users keep their files organized without manual effort.

3.Features
Automatic file classification based on content
Semantic similarity detection
Automatic folder creation
Real-time file monitoring
Live 2D visualization of file clusters
Works with TXT and PDF files

4.Tech Stack
Language: Pytho
Environment: Jupyter Notebook
Libraries
scikit-learn (TF-IDF, clustering)
numpy
pandas
matplotlib (visualization)
PyPDF2 (PDF text extraction)
os, shutil (file handling)

5.How to Run the Project
Step 1: Install dependencies
Open terminal or Anaconda Prompt and run:
pip install scikit-learn matplotlib pandas numpy PyPDF2

Step 2: Project structure
Create a folder structure like this:
root_folder/
│
├── notebook.ipynb
├── files/
│   ├── file1.txt
│   ├── file2.pdf
│   ├── file3.txt

Step 3: Run the notebook
Open Jupyter Notebook.
Open notebook.ipynb.
Run all cells.
The system will:
Read files
Analyze content
Create clusters
Organize files into folders
Dependencies

Install using:
pip install scikit-learn matplotlib pandas numpy PyPDF2
Important Instructions
Only TXT and PDF files are supported.
Place all files inside the files folder.
Do not rename the main notebook.
Ensure all dependencies are installed before running.

6.Demo Video
https://drive.google.com/your-demo-video-link

7.Demo Images
![Cluster View](images/cluster.png)
![Folder Output](images/output.png)

