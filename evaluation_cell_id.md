When giving a course, we want to link students notebooks cells with the teachers one:

![](https://github.com/guydegnol/bulkhours/blob/main/data/Evaluation.gif)

To do that, we need , you need to tag a cell using `evaluation_cell_id` magic method (lmine or cell). 
By doing this, your cell will link several users cells (example: between one teacher with his students).


```console
%%evaluation_cell_id -h 

usage: %%evaluation_cell_id -i CELL_ID 
            [-t {base,checkboxes,bkcode,code_project,codetext,floatslider,formula,intslider,markdown,radios,bkscript,table,textarea}]
            [-w WIDGETS] [-l LABEL] [-o OPTIONS] [-d DEFAULT]
            [-u USER] [-a ANSWER] [-h] [-p PUPPET]
```

You have several types of cell available, 

