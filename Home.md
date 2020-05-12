Welcome to the Intelligent-Interactive-Systems-Project wiki!

> Note! This document is for developers. 

# Development Guide

In this Wiki, We will introduce what should you do to contribute this project.



## For the developer of gesture recognition system

You should git clone this project 
 in your environment. 
``` 
git clone https://github.com/nanguoyu/Intelligent-Interactive-Systems-Project.git
cd Intelligent-Interactive-Systems-Project
pip install -r requirements.txt
pip install .
python DownloadWeights.py
```
Then you should implement these
- train a neural network model and save it at /Intelligent-Interactive-Systems-Project/RPSLSPlayer/model/
- implement a python class [gestureRecognition](https://github.com/nanguoyu/Intelligent-Interactive-Systems-Project/blob/master/RPSLSPlayer/core/recognition.py). You can see the target in the commit of its father class [recognition](https://github.com/nanguoyu/Intelligent-Interactive-Systems-Project/blob/be4f6f47d95f821a3c4ea463fb8e3b84d2a55d6e/RPSLSPlayer/core/recognition.py#L8). The important part is the function [recognize](https://github.com/nanguoyu/Intelligent-Interactive-Systems-Project/blob/be4f6f47d95f821a3c4ea463fb8e3b84d2a55d6e/RPSLSPlayer/core/recognition.py#L41). 

## For the developer of Kotlin Program(The virtual agent)

You should git clone this project 
 in your environment. 
``` 
git clone https://github.com/nanguoyu/Intelligent-Interactive-Systems-Project.git
cd Intelligent-Interactive-Systems-Project
pip install -r requirements.txt
pip install .
python DownloadWeights.py
```
Then you can start the API system and its extraction and recognition server:

If your environment is windows 64, you should run **start_app_win64.bat** and do not close its window.

If your environment is mac os, you should run **start_app_macos.sh** and do not close its window. (If this script does not work. Please let we know.)

Then you should implement these:
- The Kotlin program of Rock, Paper, Scissors, Lizard, Spock Player (RPSLSPlayer )
- A client function to post image (encoded in base64) to the API. A python example locates at [test_app.py](https://github.com/nanguoyu/Intelligent-Interactive-Systems-Project/blob/master/tests/test_app.py)
You can try run test_app.py and know what you will get, then implement the same function in Kotlin. **Note** When you are going to get gesture from the response of API, you should check the response['code'] firstly. Only when it is 200, you can get valid result from API. When the code is 402, it means that the gestureRecognition works incorrectly. When the code is 502, it means that landmarkExtraction works incorrectly. 




