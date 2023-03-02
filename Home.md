# TEXT SUMMARIZATION
****
## Introduction:
Text summarization is a subdomain of Natural Language Processing (NLP) that deals with extracting summaries from huge chunks of texts. There are two main types of techniques used for text summarization: NLP-based techniques and deep learning-based techniques. we will see an NLP-based technique for text summarization. We will not use any machine learning library in this article. Rather we will simply use Python's NLTK library for summarizing articles.



## Tools:
•Python Language
Python is a high-level, general-purpose and a very popular programming language. Python programming language (latest Python 3) is being used in web development, Machine Learning applications, along with all cutting-edge technology in Software Industry. Python Programming Language is very well suited for Beginners, also for experienced programmers with other programming languages like C++ and Java.

•NLTK
The Natural Language Toolkit, or more commonly NLTK, is a suite of libraries and programs for symbolic and statistical natural language processing (NLP) for English written in the Python programming language.
•Tkinter
Tkinter is the inbuilt python module that is used to create GUI applications. It is one of the most commonly used modules for creating GUI applications in Python as it is simple and easy to work with. It gives an object-oriented interface to the Tk GUI toolkit.
•Docx
python-docx is a Python library for creating and updating Microsoft Word (.docx)

## Text Summarization Steps
we will explain the steps involved in text summarization using keyword extraction algorithm and NLP techniques.
•	Convert Paragraphs to Sentences
We first need to convert the whole paragraph into sentences. The most common way of converting paragraphs to sentences is to split the paragraph whenever a period is encountered.
•	Text Preprocessing
After converting paragraph to sentences, we need to remove all the special characters, stop words and numbers from all the sentences.
•	Tokenizing the Sentences
We need to tokenize all the sentences to get all the words that exist in the sentences.
•	Find Weighted Frequency of Occurrence
Next, we need to find the weighted frequency of occurrences of all the words. We can find the weighted frequency of each word by dividing its frequency by the frequency of the most occurring word.
•	Replace Words by Weighted Frequency in Original Sentences
The final step is to plug the weighted frequency in place of the corresponding words in original sentences and finding their sum. It is important to mention that weighted frequency for the words removed during preprocessing (stop words, punctuation, digits etc.)
•	Sort Sentences in Descending Order of Sum
The final step is to sort the sentences in inverse order of their sum. The sentences with the highest frequencies summarize the text.

## Results:
In this section we will see what the interface we built with a library looks like and how to deal with it, we will also see how the program works and the result we get.
•	GUI
The interface consists of: 
1.	Text input box:
This box is used to display and enter the text to be processed
2.	Text output box:
This box is used to display processed text
3.	button to summarize the text
This button processes the entered text into the result box
4.	button to clear text
This button clears the input box and the output box
5.	Button to insert text from a Word file
6.	Button to enter text from a text file



