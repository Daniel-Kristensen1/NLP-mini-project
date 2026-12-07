
# NLP mini project

In this project I am tasked with creating four diffrent authorship classification models. The models are tasked with determining wheater the author of a text is a human or a large language model. 

The four diffrent models i was tasked with creating are as follows:
1. Statistical model with linguistic features
2. classifier using word embeddings
3. finetuning a pre-trained transformer
4. LLM prompting baseline

## DATA
To train and evaluate these models I have access to three datasets. A training set, development set and a test set. 

| DATA  | Amount | Human (0) | Machine (1) |
|-------|-------:|----------:|------------:|
| Train | 23,707 |     9,101 |      14,606 |
| Dev   |  1,795 |       639 |       1,156 |
| Test  |  1,794 |       638 |       1,156 |

Each line in the datasets consist of an ID, text, model, label and genre. Throughout this project I only work with text and label. Model and genre are not used as training data for any model. 

## Models
Here I will give an overview of the diffrent authorship classification models. 

### Statisical model with linguistic features: 
The statistical model is a logistic regression model trained on linguistic features extracted from the texts in the train dataset. 
The 23 linguistic features has been seperated into two categories: Base features and Part-of_Speech (POS) features. 

Base features: 
These features describe general characteristics of the text. 
- stopword_ratio
- punctuation_ratio
- count_characters
- characters_per_token
- count_tokens

POS features: 
The POS features describe the gramatical composition of the text. Using POS tagging each token is assigned a gramatical category such as noun, verb, adjective or pronoun. 
There is a total of 18 POS features extracted. Each feature represents the frequency of the POS category in the text. 
The pourpose of using POS is to capture the potential diffrences in the grammatical patterns between human and machine texts. 

Intrinsic evaluation: 
The model is evaluated by examining the learned coefficients of the logistic regression model. Each of the coefficients represents the influence the corresponding feature has on the models classification. The magnitude of these correficients is an indicator of the features importance. Positive coeficients are assosiated with machine written texts while negative coeficients are associated with human written texts. 
This evaluation provides insight into what linguistic features the model relies on when distinguishing between the two classes. 

### Classifier using word embeddings 
The word embedding classifier is also a logistic regression model trained on embeddings created with a pretrained fastText model. The texts are embedded into 300 dimentional embedding vectors  with fastText and then these embeddings are used to train the logistic regression model. 
A grid search with 5-fold stratified cross validation is also used to find the optimal hyperparameters for training the model on these embeddings. 

fastText model: cc.en.300.bin

Intrinsic evaluation: 
This model is evaluated on Nearest Neighbor Purity. For each text in the dataset the 10 nearest neigbors in the embedding space is investigated to see if they belong to the same class. They are identified using cosine distance and the purity is a measure of the calculated proportion of neighbors sharing the same class as the sample. This is done to investigate how well human written texts are locally seperated from machine written text in the embedding space. 

### Finetuning a pretrained transformer 
In this section I have finetuned a pretrained BERT transformer model and given it a binary classification head, so it can classify and distinguish human text from machine text.  
Both the pretrained BERT encoder and the classification head have been fine-tuned with one epoch.  

BERT model: bert-base-uncased

The texts are tokenized using the corresponding BERT tokenizer, with a maximum sequence length of 512 tokens. Meaning big parts of the texts in the datasets are cut off and the model only performs its classification on the first 512 tokens in the texts. 

Intrinsic evaluation: 
For this evaluation Nearest Neighbor Purity is used again. This time on the 768 dimentional CLS embeddings extracted from the final transformer layer in the model. These embeddings are extracted before and after fine tuning to invesigate wheater finetuning improves the local seperation of the human texts and the mahcine texts in the embedding space. Again purity is calculated by evaluating each data sample on its 10 neighbours. 

### LLM prompting Baseline 
The LLM baseline is based on and instriction-tunde language model. This model is not trained on the training set like the other classifiers, but instead I use zero-shot prompting to perform classification. This means that I haven given the model any prenotion about what is human written text or machine written text. It only has the inital system prompt and user prompt as information. 
When it recieves a text it is then prompted to determe wheather it is human written text or machine written text. It then responds with either HUMAN or MACHINE.   

LLM model: Qwen2.5-1.5B-Instruct

System prompt: 
"You are a classification system, with the task of determining whether a text is written by a human or created by an AI language model.
Respond with exactly one label: HUMAN or MACHINE."

User prompt:
"Classify the creator of the following text: {text}"


## Folder structure: 
Important folders: 
- _01_statistical model - contains the work on the statistical model
- _02_word_embedding    - contains the work on the word embedding model
- _03_finetuning        - contains the work on the finetuned transforemer model
- _04_LLM_baseline      - contains the workd on the LLM baseline
- _05_results           - contains the collected results of all models
- data                  - contains original data files, the extracted predictions of each model, the extracted embeddings of the BERT model before and after finetuning,                
                          and a data exporation file. 


Links to cloud services: 
Finetuned model: https://www.kaggle.com/code/danielkristensen/nlp-mini-03
LMM model: https://colab.research.google.com/drive/1nGajQ_6wcxQ4N78If8rH6QZ-Ya7bB8Q4?usp=sharing 

Use of AI: 
Throughout this project I have used ChatGPT to help me understand and produce code. Though all code has been through my own hands and evaluated by me with only a few expections. These exceptions are clealy staded in the code blocks and is often about generating visualizations. 
 
