```python
import os, shutil
```


```python
path = r"C:/Users/John/Documents/Data Analyst Bootcamp/Python/Automatic File Sorter/"
```


```python
file_names = os.listdir(path)

print(file_names)
```

    ['docx files', 'jpg files', 'pptx files', 'xlsx files']
    


```python
folder_names = ['xlsx files', 'pptx files', 'docx files', 'jpg files']

for loop in range(0,4):
    if not os.path.exists(path + folder_names[loop]):
        os.makedirs((path + folder_names[loop]))

for file in file_names:
    if ".xlsx" in file and not os.path.exists(path + "xlsx/" + file):
        shutil.move(path + file, path + "xlsx files/" + file)
    elif ".pptx" in file and not os.path.exists(path + "pptx/" + file):
        shutil.move(path + file, path + "pptx files/" + file)
    elif ".docx" in file and not os.path.exists(path + "docx/" + file):
        shutil.move(path + file, path + "docx files/" + file)
    elif ".jpg" in file and not os.path.exists(path + "jpg/" + file):
        shutil.move(path + file, path + "jpg files/" + file)
```


```python

```


```python

```
