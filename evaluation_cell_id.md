[📖Description](#Description) [📎Signature](#Signature) [📜Parameters](#Parameters) [📈Examples](#Examples)

### Description

When giving a course, we want to link students notebooks cells with the teachers one:

![](https://huggingface.co/datasets/guydegnol/bulkhours/resolve/main/Evaluation.gif)


To do that, we need to tag a [cell](glossary#notebook_cell) with a unique id.
This is the purpose of the [magic command](glossary#magic_command) `evaluation_cell_id`
Let's look at the help menu of the command:

### Signature
```console
%%evaluation_cell_id -h 

usage: %%evaluation_cell_id -i CELL_ID 
            [-t {base,checkboxes,bkcode,code_project,codetext,floatslider,formula,intslider,markdown,radios,bkscript,table,textarea}]
            [-w WIDGETS] [-l LABEL] [-o OPTIONS] [-d DEFAULT]
            [-u USER] [-a ANSWER] [-h] [-p PUPPET]
```

You have several types of cell available, 

### Parameters
* **CELL_ID**: unique id of the cell, specific to an exercice
* **CELL_TYPE**: subject of the course. Recommended to be unique for one entire subject
* **LABEL**: id of the current notenook. Recommended to be unique per notebook
* **WIDGETS**: database variable is used to configure the evaluation database
* **OPTIONS**: database variable is used to configure the evaluation database


### Examples
```console
%%evaluation_cell_id -i cpp
%%evaluation_cell_id -i cuda -w sc -l Générer la somme de 2 vecteurs avec CUDA
%evaluation_cell_id -i quadri -t code_project -o quadrilater.h,quadrilater.cpp,Makefile -p height=300px,width=950px
```

```console
%%evaluation_cell_id -i quizz -t bkscript

%evaluation_cell_id -i isly -t intslider -l Combien mesure la tour Eiffel 🗼 (en mètres) ? -o 10;800 -d 10
%evaluation_cell_id -i mult -t codetext -l 3x4 = -d 0
%evaluation_cell_id -i cbox -t checkboxes -l 3x4 -o 11;12;5;6x2
%evaluation_cell_id -i tab -t table -o ;0.5 kpc;1 kpc;1.5 kpc;2 kpc;;v(km/s);I;I;I;I
%evaluation_cell_id -i radios -t radios -l Quelle est votre pizza préférée 🍕? -o margherita;regina;diavola
%evaluation_cell_id -i tarea -t textarea -l Pensez-vous avoir besoin d'un serveur de calcul 😀 ?
```


