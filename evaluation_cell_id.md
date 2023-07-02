

A typical case is a student and a teacher who wants to share cell information:

![](data/Evaluation.gif)

To evaluate a notebook, you need to tag a cell using `evaluation_cell_id` magic method (lmine or cell). 
By doing this, your cell will link several users cells (example: between one teacher with his students).


```console
%%evaluation_cell_id -h 

usage: %%evaluation_cell_id -i CELL_ID 
            [-t {base,checkboxes,bkcode,code_project,codetext,floatslider,formula,intslider,markdown,radios,bkscript,table,textarea}]
            [-w WIDGETS] [-l LABEL] [-o OPTIONS] [-d DEFAULT]
            [-u USER] [-a ANSWER] [-h] [-p PUPPET]
```

You have several types of cell available, 

