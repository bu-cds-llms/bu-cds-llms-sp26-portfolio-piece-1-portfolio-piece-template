# From Text to Tokens, in different languages 

## Overview 
This portfolio piece explores the different methods to convert text to tokens, such as stemming, lemmatization, and a deeper dive into BPE. This portfolio piece offers a self-coded visualization of BPE, and a visualization of BPE using the Python library [`tiktoken`](https://pypi.org/project/tiktoken/), which is a tokeniser used with OpenAI's models. 

## Methods 
In order to have a better understanding of BPE, I first coded BPE myself. Then, to have a more accurate reflection on how token merges are done through languages, I utilized [`tiktoken`](https://pypi.org/project/tiktoken/) to visualize token merges and number of merges done. Furthermore, I looked into previous academic work on tokenizers. 

## Findings 
OpenAI's tokenizer was used to tokenizer "Hello world!" in 9 languages, and one emoji string. The least number of merges needed was in English, requiring 10 merged. The most number of merges needed was for Japanese, with other Asian languages (Korean, Hindi) being second for most number of merges (14). 

## How to Run 
You can run the notebook by running all cells. The last cell in the notebook can be used to test other strings. 

## Requirements 
Requirements are as follows:
```
nltk
numpy
pandas
sklearn
tiktoken
```
Requirements can also be found in `requirements.txt`

## Downloading Data 
Because the portfolio piece is mostly about BPE, there is no big dataset that needs to be downloaded. The first half of the lab is a continuation of Discussion 1, where the data is downloaded from IMDB. Therefore, there is not other big dataset needed. 