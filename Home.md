Welcome to the opps wiki!
IR
Demonstrate all bitwise operators.
Def operation():
name=input(“Enter IR
Demonstrate all bitwise operators.
Def operation():
name=input(“Enter your name:”)
roll=input(“Enter your roll no:”)
a=int(input(“enter the first values: ”))
b=int(input(“enter the second values: ”))
print(“a & b =”,a & b)
print(“a | b =”,a | b)
print(“~a”,~a)
print(“a ^ b =”,a ^ b)
print(“a >> 2=”,a >> 2)
print(“a << 2=”,a << 2)
operations()
find the vector of the string in given documents
name=input("Enter your name :")
roll=input("Enter your Roll no:")
def vofstr(t,x):

    for i in range(0,len(x)):
        if t in x:
            return 1
        else:
            return 0
s1=[item for item in input('Enter 1st string:').split()]
s2=[item for item in input('Enter 2nd string:').split()]
s3=[item for item in input('Enter 3rd string:').split()]
t=str(input("Enter the word:"))
print("vector:",vofstr(t,s1),vofstr(t,s2),vofstr(t,s3))
edit distance between strings s1 and s2.
def editDistance(str1, str2, m, n):
    if m == 0:
        return n
    if n == 0:
        return m
    if str1[m-1] == str2[n-1]:
        return editDistance(str1, str2, m-1, n-1)
    return 1 + min(editDistance(str1, str2, m, n-1),
                   editDistance(str1, str2, m-1, n),
                   editDistance(str1, str2, m-1, n-1)
                   )
str1 = ""
str2 = ""
print(editDistance(str1, str2, len(str1), len(str2)))
Pre-processing of a Text Documen tstop word removal
pip install numpy
pip install nltk
Python
import nltk
nltk.download()
from nltk.tokenize import word_tokenize
word_tokenize("This is a Sample Sentence")
from nltk.corpus import stopwords
stopwords.words('english')

import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
nltk.download ('stopwords')
nltk.download ('punkt')
print("Name and Roll No.")
print(stopwords.words('english'))
sample_text = "This is sample sentence"
text_tokens = word_tokenize(sample_text)
tokens_without_sw = [word for word in text_tokens if not word in
stopwords.words('english')]
print('~'*15,'Sample Text','~'*15)
print('Original Text :- ', text_tokens)
print('Text Without Stopwords :- ', tokens_without_sw)
print('~'*15,'File Text','~'*15)
file=open(r'')
line=file.read()
file_text_tokens = word_tokenize(line)
file_tokens_without_sw = [word for word in file_text_tokens if not word in
stopwords.words('english')]
print('Original Text :- ', file_text_tokens)
print('Text Without Stopwords :- ', file_tokens_without_sw)
file.close()










Compute Similarity between two text documents.( Use Cosine Similarity with BOW model) 
print(“”)
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
x=input(“enter 1st string: ”).lower()
y=input(“enter 2nd string: ”).lower()
x_list=word_tokenize(x)
y_list=word_tokenize(y)
sw=stopwords.words(“english”)
11 = [];12 =[]
x_set = {w for w in x_list if not w in sw}
y_set = {w for w in y_list if not w in sw}
rvector=x_set.union(y_set)
for w in rvector:
if w in x_set: 11.append(1)
else: 11.append(0)
if w in y_set: 12.append(1)
else: 12.append(0)
c=0
for i in range(len(rvector)):
c+=11[i]*12[i]
cosine = c / float((sum(11)*sum(12))**0.5)
print(“similarity:”,cosine)
pip install scikit-learn
pip install numpy
pip install nltk 

using bs4
import requests
from bs4 import BeautifulSoup
url=("[www.facebook.com&quot](about:blank);)
code=requests.get("https://"+url)
plain=code.text
s=BeautifulSoup(plain)
for link in s.find_all("a"):
print(link.get("href"))







using scrapy
sudo apt-get install python3-venv
pip install scrapy

import scrapy
class ExtractUrls(scrapy.Spider):
name = "extract"                 
 def start_requests(self):
  urls = ['https://www.geeksforgeeks.org/', ]
for url in urls:
yield scrapy.Request(url = url, callback = self.parse)

Implement Page Rank Algorithm

Import numpy as np
Def pageRank(M,num_iter : int = 100, d: float = 0.05):
N = M.shape[1]
v = np.ones(N)/n
M_hat = (d*M+(1-d)/N)
for i in range(num_iter):
v=M_hat@v
return v
M=np.array([0,0,0,0,1],
	        [0.5,0,0,0,0],
	        [0.5,1,0,0,0],
	        [0,0,1,0.5,0],
	        [0,0,0,0.5,1]])
v=pageRank(M,100, 0.85)
print(v)

Write a program to parse XML text
from xml.dom.minidom import parse
import xml.dom.minidom
DOMTree = xml.dom.minidom.parse("movies.xml")
collection = DOMTree.documentElement
if collection.hasAttribute("shelf"):
   print("Root element :",collection.getAttribute("shelf"))
   movies = collection.getElementsByTagName("movie")
for movie in movies:
   print("*****Movie*****")
   if movie.hasAttribute("title"):
      print("Title: %s" % movie.getAttribute("title"))
type = movie.getElementsByTagName('type')[0]
   print("Type: %s" % type.childNodes[0].data)
   format = movie.getElementsByTagName('format')[0]
   print("Format: %s" % format.childNodes[0].data)
   rating = movie.getElementsByTagName('rating')[0]
   print("Rating: %s" % rating.childNodes[0].data)
   rating = movie.getElementsByTagName('stars')[0]
   print("Stars: %s" % rating.childNodes[0].data)
   description = movie.getElementsByTagName('description')[0]
   print("Description: %s" % description.childNodes[0].data)

collection shelf="New Arrivals">

<movie title="Enemy Behind">
   <type>War, Thriller</type>
   <format>DVD</format>
   <year>2003</year>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Talk about a US-Japan war</description>
</movie>

<movie title="Transformers">
   <type>Anime, Science Fiction</type>
   <format>DVD</format>
   <year>1989</year>
   <rating>R</rating>
   <stars>8</stars>
   <description>A schientific fiction</description>
</movie>

   <movie title="Trigun">
   <type>Anime, Action</type>
   <format>DVD</format>
   <episodes>4</episodes>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Vash the Stampede!</description>
</movie>

<movie title="Ishtar">
   <type>Comedy</type>
   <format>VHS</format>
   <rating>PG</rating>
   <stars>2</stars>
   <description>Viewable boredom</description>
</movie>

</collection>

map-reduce program to count the number of occurrences of each alphabetic character in the given dataset. The count for each letter should be case-insensitive (i.e., include both upper-case and lower-case versions of the letter; Ignore non-alphabetic characters).
print("harsh rajput t094")
data = 'Character Count Practical'
def mapper(data):
    char_counts = {}
    for char in data:
        if char.isalpha():
            char = char.lower()
            if char in char_counts:
                char_counts[char] += 1
            else:
                char_counts[char] = 1
    return char_counts
def reducer(data):
    char_counts = {}
    for count_dict in data:
        for char, count in count_dict.items():
            if char in char_counts:
                char_counts[char] += count
            else:
                char_counts[char] = count
    return char_counts
mapped_data = [mapper(char) for char in data]
reduced_data = reducer(mapped_data)
print(reduced_data)IR
Demonstrate all bitwise operators.
Def operation():
name=input(“Enter your name:”)
roll=input(“Enter your roll no:”)
a=int(input(“enter the first values: ”))
b=int(input(“enter the second values: ”))
print(“a & b =”,a & b)
print(“a | b =”,a | b)
print(“~a”,~a)
print(“a ^ b =”,a ^ b)
print(“a >> 2=”,a >> 2)
print(“a << 2=”,a << 2)
operations()
find the vector of the string in given documents
name=input("Enter your name :")
roll=input("Enter your Roll no:")
def vofstr(t,x):

    for i in range(0,len(x)):
        if t in x:
            return 1
        else:
            return 0
s1=[item for item in input('Enter 1st string:').split()]
s2=[item for item in input('Enter 2nd string:').split()]
s3=[item for item in input('Enter 3rd string:').split()]
t=str(input("Enter the word:"))
print("vector:",vofstr(t,s1),vofstr(t,s2),vofstr(t,s3))
edit distance between strings s1 and s2.
def editDistance(str1, str2, m, n):
    if m == 0:
        return n
    if n == 0:
        return m
    if str1[m-1] == str2[n-1]:
        return editDistance(str1, str2, m-1, n-1)
    return 1 + min(editDistance(str1, str2, m, n-1),
                   editDistance(str1, str2, m-1, n),
                   editDistance(str1, str2, m-1, n-1)
                   )
str1 = ""
str2 = ""
print(editDistance(str1, str2, len(str1), len(str2)))
Pre-processing of a Text Documen tstop word removal
pip install numpy
pip install nltk
Python
import nltk
nltk.download()
from nltk.tokenize import word_tokenize
word_tokenize("This is a Sample Sentence")
from nltk.corpus import stopwords
stopwords.words('english')

import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
nltk.download ('stopwords')
nltk.download ('punkt')
print("Name and Roll No.")
print(stopwords.words('english'))
sample_text = "This is sample sentence"
text_tokens = word_tokenize(sample_text)
tokens_without_sw = [word for word in text_tokens if not word in
stopwords.words('english')]
print('~'*15,'Sample Text','~'*15)
print('Original Text :- ', text_tokens)
print('Text Without Stopwords :- ', tokens_without_sw)
print('~'*15,'File Text','~'*15)
file=open(r'')
line=file.read()
file_text_tokens = word_tokenize(line)
file_tokens_without_sw = [word for word in file_text_tokens if not word in
stopwords.words('english')]
print('Original Text :- ', file_text_tokens)
print('Text Without Stopwords :- ', file_tokens_without_sw)
file.close()










Compute Similarity between two text documents.( Use Cosine Similarity with BOW model) 
print(“”)
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
x=input(“enter 1st string: ”).lower()
y=input(“enter 2nd string: ”).lower()
x_list=word_tokenize(x)
y_list=word_tokenize(y)
sw=stopwords.words(“english”)
11 = [];12 =[]
x_set = {w for w in x_list if not w in sw}
y_set = {w for w in y_list if not w in sw}
rvector=x_set.union(y_set)
for w in rvector:
if w in x_set: 11.append(1)
else: 11.append(0)
if w in y_set: 12.append(1)
else: 12.append(0)
c=0
for i in range(len(rvector)):
c+=11[i]*12[i]
cosine = c / float((sum(11)*sum(12))**0.5)
print(“similarity:”,cosine)
pip install scikit-learn
pip install numpy
pip install nltk 

using bs4
import requests
from bs4 import BeautifulSoup
url=("[www.facebook.com&quot](about:blank);)
code=requests.get("https://"+url)
plain=code.text
s=BeautifulSoup(plain)
for link in s.find_all("a"):
print(link.get("href"))







using scrapy
sudo apt-get install python3-venv
pip install scrapy

import scrapy
class ExtractUrls(scrapy.Spider):
name = "extract"                 
 def start_requests(self):
  urls = ['https://www.geeksforgeeks.org/', ]
for url in urls:
yield scrapy.Request(url = url, callback = self.parse)

Implement Page Rank Algorithm

Import numpy as np
Def pageRank(M,num_iter : int = 100, d: float = 0.05):
N = M.shape[1]
v = np.ones(N)/n
M_hat = (d*M+(1-d)/N)
for i in range(num_iter):
v=M_hat@v
return v
M=np.array([0,0,0,0,1],
	        [0.5,0,0,0,0],
	        [0.5,1,0,0,0],
	        [0,0,1,0.5,0],
	        [0,0,0,0.5,1]])
v=pageRank(M,100, 0.85)
print(v)

Write a program to parse XML text
from xml.dom.minidom import parse
import xml.dom.minidom
DOMTree = xml.dom.minidom.parse("movies.xml")
collection = DOMTree.documentElement
if collection.hasAttribute("shelf"):
   print("Root element :",collection.getAttribute("shelf"))
   movies = collection.getElementsByTagName("movie")
for movie in movies:
   print("*****Movie*****")
   if movie.hasAttribute("title"):
      print("Title: %s" % movie.getAttribute("title"))
type = movie.getElementsByTagName('type')[0]
   print("Type: %s" % type.childNodes[0].data)
   format = movie.getElementsByTagName('format')[0]
   print("Format: %s" % format.childNodes[0].data)
   rating = movie.getElementsByTagName('rating')[0]
   print("Rating: %s" % rating.childNodes[0].data)
   rating = movie.getElementsByTagName('stars')[0]
   print("Stars: %s" % rating.childNodes[0].data)
   description = movie.getElementsByTagName('description')[0]
   print("Description: %s" % description.childNodes[0].data)

collection shelf="New Arrivals">

<movie title="Enemy Behind">
   <type>War, Thriller</type>
   <format>DVD</format>
   <year>2003</year>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Talk about a US-Japan war</description>
</movie>

<movie title="Transformers">
   <type>Anime, Science Fiction</type>
   <format>DVD</format>
   <year>1989</year>
   <rating>R</rating>
   <stars>8</stars>
   <description>A schientific fiction</description>
</movie>

   <movie title="Trigun">
   <type>Anime, Action</type>
   <format>DVD</format>
   <episodes>4</episodes>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Vash the Stampede!</description>
</movie>

<movie title="Ishtar">
   <type>Comedy</type>
   <format>VHS</format>
   <rating>PG</rating>
   <stars>2</stars>
   <description>Viewable boredom</description>
</movie>

</collection>

map-reduce program to count the number of occurrences of each alphabetic character in the given dataset. The count for each letter should be case-insensitive (i.e., include both upper-case and lower-case versions of the letter; Ignore non-alphabetic characters).
print("harsh rajput t094")
data = 'Character Count Practical'
def mapper(data):
    char_counts = {}
    for char in data:
        if char.isalpha():
            char = char.lower()
            if char in char_counts:
                char_counts[char] += 1
            else:
                char_counts[char] = 1
    return char_counts
def reducer(data):
    char_counts = {}
    for count_dict in data:
        for char, count in count_dict.items():
            if char in char_counts:
                char_counts[char] += count
            else:
                char_counts[char] = count
    return char_counts
mapped_data = [mapper(char) for char in data]
reduced_data = reducer(mapped_data)
print(reduced_data)your name:”)
roll=input(“Enter your roll no:”)
a=int(input(“enter the first values: ”))
b=int(input(“enter the second values: ”))
print(“a & b =”,a & b)
print(“a | b =”,a | b)
print(“~a”,~a)
print(“a ^ b =”,a ^ b)
print(“a >> 2=”,a >> 2)
print(“a << 2=”,a << 2)
operations()
find the vector of the string in given documents
name=input("Enter your name :")
roll=input("Enter your Roll no:")
def vofstr(t,x):

    for i in range(0,len(x)):
        if t in x:
            return 1
        else:
            return 0
s1=[item for item in input('Enter 1st string:').split()]
s2=[item for item in input('Enter 2nd string:').split()]
s3=[item for item in input('Enter 3rd string:').split()]
t=str(input("Enter the word:"))
print("vector:",vofstr(t,s1),vofstr(t,s2),vofstr(t,s3))
edit distance between strings s1 and s2.
def editDistance(str1, str2, m, n):
    if m == 0:
        return n
    if n == 0:
        return m
    if str1[m-1] == str2[n-1]:
        return editDistance(str1, str2, m-1, n-1)
    return 1 + min(editDistance(str1, str2, m, n-1),
                   editDistance(str1, str2, m-1, n),
                   editDistance(str1, str2, m-1, n-1)
                   )
str1 = ""
str2 = ""
print(editDistance(str1, str2, len(str1), len(str2)))
Pre-processing of a Text Documen tstop word removal
pip install numpy
pip install nltk
Python
import nltk
nltk.download()
from nltk.tokenize import word_tokenize
word_tokenize("This is a Sample Sentence")
from nltk.corpus import stopwords
stopwords.words('english')

import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
nltk.download ('stopwords')
nltk.download ('punkt')
print("Name and Roll No.")
print(stopwords.words('english'))
sample_text = "This is sample sentence"
text_tokens = word_tokenize(sample_text)
tokens_without_sw = [word for word in text_tokens if not word in
stopwords.words('english')]
print('~'*15,'Sample Text','~'*15)
print('Original Text :- ', text_tokens)
print('Text Without Stopwords :- ', tokens_without_sw)
print('~'*15,'File Text','~'*15)
file=open(r'')
line=file.read()
file_text_tokens = word_tokenize(line)
file_tokens_without_sw = [word for word in file_text_tokens if not word in
stopwords.words('english')]
print('Original Text :- ', file_text_tokens)
print('Text Without Stopwords :- ', file_tokens_without_sw)
file.close()










Compute Similarity between two text documents.( Use Cosine Similarity with BOW model) 
print(“”)
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
x=input(“enter 1st string: ”).lower()
y=input(“enter 2nd string: ”).lower()
x_list=word_tokenize(x)
y_list=word_tokenize(y)
sw=stopwords.words(“english”)
11 = [];12 =[]
x_set = {w for w in x_list if not w in sw}
y_set = {w for w in y_list if not w in sw}
rvector=x_set.union(y_set)
for w in rvector:
if w in x_set: 11.append(1)
else: 11.append(0)
if w in y_set: 12.append(1)
else: 12.append(0)
c=0
for i in range(len(rvector)):
c+=11[i]*12[i]
cosine = c / float((sum(11)*sum(12))**0.5)
print(“similarity:”,cosine)
pip install scikit-learn
pip install numpy
pip install nltk 

using bs4
import requests
from bs4 import BeautifulSoup
url=("[www.facebook.com&quot](about:blank);)
code=requests.get("https://"+url)
plain=code.text
s=BeautifulSoup(plain)
for link in s.find_all("a"):
print(link.get("href"))







using scrapy
sudo apt-get install python3-venv
pip install scrapy

import scrapy
class ExtractUrls(scrapy.Spider):
name = "extract"                 
 def start_requests(self):
  urls = ['https://www.geeksforgeeks.org/', ]
for url in urls:
yield scrapy.Request(url = url, callback = self.parse)

Implement Page Rank Algorithm

Import numpy as np
Def pageRank(M,num_iter : int = 100, d: float = 0.05):
N = M.shape[1]
v = np.ones(N)/n
M_hat = (d*M+(1-d)/N)
for i in range(num_iter):
v=M_hat@v
return v
M=np.array([0,0,0,0,1],
	        [0.5,0,0,0,0],
	        [0.5,1,0,0,0],
	        [0,0,1,0.5,0],
	        [0,0,0,0.5,1]])
v=pageRank(M,100, 0.85)
print(v)

Write a program to parse XML text
from xml.dom.minidom import parse
import xml.dom.minidom
DOMTree = xml.dom.minidom.parse("movies.xml")
collection = DOMTree.documentElement
if collection.hasAttribute("shelf"):
   print("Root element :",collection.getAttribute("shelf"))
   movies = collection.getElementsByTagName("movie")
for movie in movies:
   print("*****Movie*****")
   if movie.hasAttribute("title"):
      print("Title: %s" % movie.getAttribute("title"))
type = movie.getElementsByTagName('type')[0]
   print("Type: %s" % type.childNodes[0].data)
   format = movie.getElementsByTagName('format')[0]
   print("Format: %s" % format.childNodes[0].data)
   rating = movie.getElementsByTagName('rating')[0]
   print("Rating: %s" % rating.childNodes[0].data)
   rating = movie.getElementsByTagName('stars')[0]
   print("Stars: %s" % rating.childNodes[0].data)
   description = movie.getElementsByTagName('description')[0]
   print("Description: %s" % description.childNodes[0].data)

collection shelf="New Arrivals">

<movie title="Enemy Behind">
   <type>War, Thriller</type>
   <format>DVD</format>
   <year>2003</year>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Talk about a US-Japan war</description>
</movie>

<movie title="Transformers">
   <type>Anime, Science Fiction</type>
   <format>DVD</format>
   <year>1989</year>
   <rating>R</rating>
   <stars>8</stars>
   <description>A schientific fiction</description>
</movie>

   <movie title="Trigun">
   <type>Anime, Action</type>
   <format>DVD</format>
   <episodes>4</episodes>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Vash the Stampede!</description>
</movie>

<movie title="Ishtar">
   <type>Comedy</type>
   <format>VHS</format>
   <rating>PG</rating>
   <stars>2</stars>
   <description>Viewable boredom</description>
</movie>

</collection>

map-reduce program to count the number of occurrences of each alphabetic character in the given dataset. The count for each letter should be case-insensitive (i.e., include both upper-case and lower-case versions of the letter; Ignore non-alphabetic characters).
print("harsh rajput t094")
data = 'Character Count Practical'
def mapper(data):
    char_counts = {}
    for char in data:
        if char.isalpha():
            char = char.lower()
            if char in char_counts:
                char_counts[char] += 1
            else:
                char_counts[char] = 1
    return char_counts
def reducer(data):
    char_counts = {}
    for count_dict in data:
        for char, count in count_dict.items():
            if char in char_counts:
                char_counts[char] += count
            else:
                char_counts[char] = count
    return char_counts
mapped_data = [mapper(char) for char in data]
reduced_data = reducer(mapped_data)
print(reduced_data)IR
Demonstrate all bitwise operators.
Def operation():
name=input(“Enter your name:”)
roll=input(“Enter your roll no:”)
a=int(input(“enter the first values: ”))
b=int(input(“enter the second values: ”))
print(“a & b =”,a & b)
print(“a | b =”,a | b)
print(“~a”,~a)
print(“a ^ b =”,a ^ b)
print(“a >> 2=”,a >> 2)
print(“a << 2=”,a << 2)
operations()
find the vector of the string in given documents
name=input("Enter your name :")
roll=input("Enter your Roll no:")
def vofstr(t,x):

    for i in range(0,len(x)):
        if t in x:
            return 1
        else:
            return 0
s1=[item for item in input('Enter 1st string:').split()]
s2=[item for item in input('Enter 2nd string:').split()]
s3=[item for item in input('Enter 3rd string:').split()]
t=str(input("Enter the word:"))
print("vector:",vofstr(t,s1),vofstr(t,s2),vofstr(t,s3))
edit distance between strings s1 and s2.
def editDistance(str1, str2, m, n):
    if m == 0:
        return n
    if n == 0:
        return m
    if str1[m-1] == str2[n-1]:
        return editDistance(str1, str2, m-1, n-1)
    return 1 + min(editDistance(str1, str2, m, n-1),
                   editDistance(str1, str2, m-1, n),
                   editDistance(str1, str2, m-1, n-1)
                   )
str1 = ""
str2 = ""
print(editDistance(str1, str2, len(str1), len(str2)))
Pre-processing of a Text Documen tstop word removal
pip install numpy
pip install nltk
Python
import nltk
nltk.download()
from nltk.tokenize import word_tokenize
word_tokenize("This is a Sample Sentence")
from nltk.corpus import stopwords
stopwords.words('english')

import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
nltk.download ('stopwords')
nltk.download ('punkt')
print("Name and Roll No.")
print(stopwords.words('english'))
sample_text = "This is sample sentence"
text_tokens = word_tokenize(sample_text)
tokens_without_sw = [word for word in text_tokens if not word in
stopwords.words('english')]
print('~'*15,'Sample Text','~'*15)
print('Original Text :- ', text_tokens)
print('Text Without Stopwords :- ', tokens_without_sw)
print('~'*15,'File Text','~'*15)
file=open(r'')
line=file.read()
file_text_tokens = word_tokenize(line)
file_tokens_without_sw = [word for word in file_text_tokens if not word in
stopwords.words('english')]
print('Original Text :- ', file_text_tokens)
print('Text Without Stopwords :- ', file_tokens_without_sw)
file.close()










Compute Similarity between two text documents.( Use Cosine Similarity with BOW model) 
print(“”)
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
x=input(“enter 1st string: ”).lower()
y=input(“enter 2nd string: ”).lower()
x_list=word_tokenize(x)
y_list=word_tokenize(y)
sw=stopwords.words(“english”)
11 = [];12 =[]
x_set = {w for w in x_list if not w in sw}
y_set = {w for w in y_list if not w in sw}
rvector=x_set.union(y_set)
for w in rvector:
if w in x_set: 11.append(1)
else: 11.append(0)
if w in y_set: 12.append(1)
else: 12.append(0)
c=0
for i in range(len(rvector)):
c+=11[i]*12[i]
cosine = c / float((sum(11)*sum(12))**0.5)
print(“similarity:”,cosine)
pip install scikit-learn
pip install numpy
pip install nltk 

using bs4
import requests
from bs4 import BeautifulSoup
url=("[www.facebook.com&quot](about:blank);)
code=requests.get("https://"+url)
plain=code.text
s=BeautifulSoup(plain)
for link in s.find_all("a"):
print(link.get("href"))







using scrapy
sudo apt-get install python3-venv
pip install scrapy

import scrapy
class ExtractUrls(scrapy.Spider):
name = "extract"                 
 def start_requests(self):
  urls = ['https://www.geeksforgeeks.org/', ]
for url in urls:
yield scrapy.Request(url = url, callback = self.parse)

Implement Page Rank Algorithm

Import numpy as np
Def pageRank(M,num_iter : int = 100, d: float = 0.05):
N = M.shape[1]
v = np.ones(N)/n
M_hat = (d*M+(1-d)/N)
for i in range(num_iter):
v=M_hat@v
return v
M=np.array([0,0,0,0,1],
	        [0.5,0,0,0,0],
	        [0.5,1,0,0,0],
	        [0,0,1,0.5,0],
	        [0,0,0,0.5,1]])
v=pageRank(M,100, 0.85)
print(v)

Write a program to parse XML text
from xml.dom.minidom import parse
import xml.dom.minidom
DOMTree = xml.dom.minidom.parse("movies.xml")
collection = DOMTree.documentElement
if collection.hasAttribute("shelf"):
   print("Root element :",collection.getAttribute("shelf"))
   movies = collection.getElementsByTagName("movie")
for movie in movies:
   print("*****Movie*****")
   if movie.hasAttribute("title"):
      print("Title: %s" % movie.getAttribute("title"))
type = movie.getElementsByTagName('type')[0]
   print("Type: %s" % type.childNodes[0].data)
   format = movie.getElementsByTagName('format')[0]
   print("Format: %s" % format.childNodes[0].data)
   rating = movie.getElementsByTagName('rating')[0]
   print("Rating: %s" % rating.childNodes[0].data)
   rating = movie.getElementsByTagName('stars')[0]
   print("Stars: %s" % rating.childNodes[0].data)
   description = movie.getElementsByTagName('description')[0]
   print("Description: %s" % description.childNodes[0].data)

collection shelf="New Arrivals">

<movie title="Enemy Behind">
   <type>War, Thriller</type>
   <format>DVD</format>
   <year>2003</year>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Talk about a US-Japan war</description>
</movie>

<movie title="Transformers">
   <type>Anime, Science Fiction</type>
   <format>DVD</format>
   <year>1989</year>
   <rating>R</rating>
   <stars>8</stars>
   <description>A schientific fiction</description>
</movie>

   <movie title="Trigun">
   <type>Anime, Action</type>
   <format>DVD</format>
   <episodes>4</episodes>
   <rating>PG</rating>
   <stars>10</stars>
   <description>Vash the Stampede!</description>
</movie>

<movie title="Ishtar">
   <type>Comedy</type>
   <format>VHS</format>
   <rating>PG</rating>
   <stars>2</stars>
   <description>Viewable boredom</description>
</movie>

</collection>

map-reduce program to count the number of occurrences of each alphabetic character in the given dataset. The count for each letter should be case-insensitive (i.e., include both upper-case and lower-case versions of the letter; Ignore non-alphabetic characters).
print("harsh rajput t094")
data = 'Character Count Practical'
def mapper(data):
    char_counts = {}
    for char in data:
        if char.isalpha():
            char = char.lower()
            if char in char_counts:
                char_counts[char] += 1
            else:
                char_counts[char] = 1
    return char_counts
def reducer(data):
    char_counts = {}
    for count_dict in data:
        for char, count in count_dict.items():
            if char in char_counts:
                char_counts[char] += count
            else:
                char_counts[char] = count
    return char_counts
mapped_data = [mapper(char) for char in data]
reduced_data = reducer(mapped_data)
print(reduced_data)


Dip

2D Linear Convolution
clc;
x =[1 ,2 ,3;4 ,5 ,6;7 ,8 ,9];
h = [1 ,1;1 ,1;1 ,1];
y = conv2(x,h);
disp(y,'Linear 2D convolution y=');

Circular Convolution
clc ;
x = input("Enter the values of x(n)");
h = input("Enter the values of h(n)");
X = fft2(x);
H = fft2(h);
Y = X.*H;
y = ifft(Y);
disp (y, 'Circular Convolution Result y = ');

Circular Convolution expressed as linear convolution plus alias.
clc ;
x = [1 ,2;3 ,4];
h = [5 ,6;7 ,8];
y = conv2 (x,h);
y1 = [y(:,1)+y(:,$),y(:,2)];
y2 = [y1(1,:)+y1($,:);y1(2,:)];
disp(y,'Linear Convolution Result y =');
disp(y2,'Circular Convolution Expressed as Linear Convolution plus alias = ');

Linear Cross Correlation of a 2D matrix
clc ;
x = [3 ,1;2 ,4];
h1 = [1 ,5;2 ,3];
h2 = h1 (:,$ : -1:1);
h = h2($: -1:1 ,:);
y = conv2 (x,h);
disp(y, "Linear Cross Correlation Result y = ");







Circular Correlation between two signals
Code:
clc ;
x = [1 ,5;2 ,4];
h = [3 ,2;4 ,1];
h = h(:,$ : -1:1) ;
h = h($: -1:1 ,:);
X = fft2 (x);
H = fft2 (h);
Y = X.*H;
y = ifft (Y);
disp(y, "Circular Correlation Result y = ");

Linear auto Correlation of a 2D matrix
Code:
clc ;
x1 = [1 ,1;1 ,1];
x2 = x1 (:,$ : -1:1);
x2 = x2($: -1:1 ,:);
x = conv2 (x1 ,x2);
disp(x, "Linear auto Correlation Result x = ");

DFT of 4x4 gray scale image.(op1)
clc ;
f = [1 ,1 ,1 ,1;1 ,1 ,1 ,1;1 ,1 ,1 ,1;1 ,1 ,1 ,1];
t = fft2(f);
disp(t, "2D DFT of given 2D image = ");
(op2)
x = imread (“”);
k=im2double(x);
t = fft2(k);
imshow(t);
title(“orignal image”);

Discrete Cosine transform of an image
clc;
clear all;
N=4;
F=zeros(1,N);
for k=1:N
for n=1:N
if (k-1)==0
C(k,n)=inv(sqrt(N));
else
C(k,n)=sqrt(2)*inv(sqrt(N))*cos(%pi*(2*(n-1)+1)*(k-1)/(2*N));
end
disp(C(k,n));
end
end

(B) KL transform for the given 2D matrix
clc ;
X = [4 ,3 ,5 ,6;4 ,2 ,7 ,7;5 ,5 ,6 ,7];
//X=[4 -2; -1 3];
[m , n ]= size (X) ;
A = [0];
E = [0];
for i =1: n
A= A + X (: , i ) ;
E= E + X (: , i ) * X (: , i)';
end
mx = A / n ; //mean ma t ri x
E = E / n;
C = E - mx * mx ';
[V , D ] = spec ( C ) ;  
d = diag ( D ) ; 
disp(d)
[d , i ] = gsort ( d ) ; 
for j = 1: length (d )
T (: , j )= V (: , i ( j ) ) ;
end
T = T'
disp (d , ' Eig e n Val u e s a r e U = ' )
disp (T , ' The e i g e n v e c t o r ma t ri x T = ' )
disp (T , ' The KL t r a nf o rm b a s i s i s = ' )
for i = 1: n
Y (: , i )= T * X (: , i ) ;
end
disp (Y , 'KL t r a n s f o r m a t i o n of t h e i n p u t ma t ri x Y = ' )
for i = 1: n
x (: , i )= T'* Y (: , i ) ;
end
disp (x , ' R e c o n s t r u c t ma t ri x of t h e g i v e n sam pl e ma t ri x X = ' )





Brightness enhancement of an image. 
a = imread('');
b = double (a) +50;
b = uint8 (b);
figure (1)
imshow (uint8(a));
title ( ' Original Image ' )
figure (2)
imshow (uint8(b));
title ( ' Enhanced Image ' )

Contrast Manipulation
Code:
a = imread ('');
a = rgb2gray (a);
b = double (a) *0.5;
b = uint8 (b);
c = double (b) *2.5;
c = uint8 (c);
figure (1)
imshow(uint8(a));
title ( 'Original Image' );
figure (2)
imshow(b);
title ( 'Decrease in Contrast' );
figure (3)
imshow(c);
title ( 'Increase in Contrast' );

 Image negative
a = imread ('');
k = 255 - double (a);
k = uint8 (k);
figure(1);
imshow (uint8(a));
title ( 'Original Image' );
figure(2);
imshow (k);
title ( 'Negative of Original Image' );





 Perform threshold operation. 
a = imread ('');
a = rgb2gray (a);
[m n] = size (a);
t = input("Enter the threshold parameter ");
for i = 1:m
for j = 1:n
if(a(i,j)<t)b(i,j)=0;
else
b(i,j) =255;
end;
end;
end;
figure (1);
imshow(uint8(a));
title ( ' Original Image ' );
figure (2);
imshow(uint8(b));
title ( ' Thresholded Image ' );
xlabel ( sprintf ( 'Threshold Value is %g ' ,t));
Perform gray level slicing without background
x = imread ('');
x = rgb2gray(x);
y = double(x);
[m n] = size(y);
L = max(x);
a = round(L/2);
b = L;
for i =1: m
for j =1: n
if(y(i,j) >=a & y(i,j) <=b)
z(i,j) = L;
else
z(i,j)=0;
end;
end;
end;
z = uint8 (z);
figure (1)
imshow(x)
title ( ' Orginal Image ' )
figure (2)
imshow(z);
title ( 'Gray Level Slicing without preserving background ' )
(A)Differentiation of Gaussian function
Code:
sigma=input(' Enter the value of sigma : ')
i= -10:.1:10;
j= -10:.1:10;
r=sqrt(i.*i+j.*j);
y=(1/( sigma ^2))*(((r.*r)/sigma ^2) -1).*exp(-r.*r/2*sigma ^2);
plot(i,y)
legend(sprintf(' The sigma value is %g ',sigma))
xtitle(' Differentiation of Gaussian function ')
(op2)
a = imread("");
a = rgb2gray(a);
imshow(a)
sigma = input('Enter the value of sigma: ');
i = -10:.1:10;
j = -10:.1:10;
r = sqrt(i.*i + j.*j);
y = (1/(sigma^2)) * (((r.*r)/(sigma^2)) - 1) .* exp(-r.*r/(2*sigma^2));
a_region = a(1:size(y, 1), 1:size(y, 2));
a_region = double(a_region);
y = y + a_region;
plot(i, y)
legend(sprintf('The sigma value is %g', sigma))
xtitle('Differentiation of Gaussian function')

Shape of DOG Filter
sigma1 = input('Enter the value of sigma1: ');
sigma2 = input('Enter the value of sigma2: ');
i = -10:.1:10;
j = -10:.1:10;
r = sqrt(i.*i+j.*j);
y1 = (1/(sigma1^2))*(((r.*r)/sigma1^2) - 1).*exp(-r.*r/2*sigma1^2);
y2 = (1/(sigma2^2))*(((r.*r)/sigma2^2) - 1).*exp(-r.*r/2*sigma2^2);
y = y1 - y2;
figure;
plot(i, y);
title('Shape of DOG Filter');
img = imread("C:\Users\ASUS\Desktop\IMG2.jpg");
img_gray = rgb2gray(img);
filtered_img = imfilter(img_gray, y);
figure;
imshow(filtered_img);
title('Filtered Image');
Edge Detection
Code:
img = imread("");
img=rgb2gray(img);
c=edge(img,'sobel',0.5)
d=edge(img,'prewitt')
e=edge(img,'canny')
f=edge(img,'log')
figure(1)
imshow(img)
title('Original Image')
figure(2)
imshow(c)
title('Sobel')
figure(3)
imshow(d)
title('Prewitt')
figure(4)
imshow(e)
title('Canny')
figure(5)
imshow(f)
title('LOG')

Image Compression
function imCompressed=compress(imFullOneChannel, SingularValuesToKeep)
    [U, Sigma, V] = svd(imFullOneChannel);
    SingularValues = diag(Sigma);
    imCompressed = U(:, 1:SingularValuesToKeep) * diag(SingularValues(1:SingularValuesToKeep)) * V(:, 1:SingularValuesToKeep)';
endfunction
im = imread("");
imshow(im);
imFull = double(im);
imCompressed (:,:,1) = compress(imFull(:,:,1),50);
imCompressed (:,:,2) = compress(imFull(:,:,2),50);
imCompressed (:,:,3) = compress(imFull(:,:,3),50);
imCompressedFinal = uint8(imCompressed);
figure(2);
imshow(imCompressedFinal);
title('Compressed Image')
imwrite(uint8(im),"C:\Users\ASUS\Desktop\IMG2.jpg");
imwrite(imCompressedFinal, "C:\Users\ASUS\Desktop\IMG2.jpg");
disp("Image Compression Done");
disp("Computing Both final sites:");
[X, ierr]=fileinfo("C:\Users\ASUS\Desktop\IMG2.jpg");
disp("Original Image:",X(1));
[X, ierr]=fileinfo("C:\Users\ASUS\Desktop\IMG2.jpg");
disp("Compressed Image:",X(1));

Run length Coding
disp("Harsh Rajput")
in_img = imread("")
in_matrix = in_img(:,:,1) * 0.299 + in_img(:,:,2) * 0.587 + in_img(:,:,3) * 0.114
m= size(in_matrix, 1)
n= size(in_matrix, 2)
y = 0
tx = [0]
o = 1
for j = 1:m
for k = 1:n
x = in_matrix (j,k)
if x == y
    tx(o) = tx(o)+1
else
    0+0+1 
    tx(0) = 1
end
y= x
end   
end
disp("code succesfull")
disp (tx)
figure(1)
imshow(in_img);
title('orignal image');







Arithmetic Coding
ima1 = imread("C:\Users\ASUS\Desktop\IMG2.jpg");
ima2 = imread("C:\Users\ASUS\Desktop\IMG.jpg");
new_size = [360 360];
image1 = imresize(ima1, new_size);
image2 = imresize(ima2, new_size);
figure(1);
imshow(ima1);
title('Original Image 1');
figure(2);
imshow(ima2);
title('Original Image 2');
addition = image1 + image2;
figure(3);
imshow(addition);
title('Addition of Images');
subtraction = image1 - image2;
figure(4);
imshow(subtraction);
title('Subtraction of Images');

Bitwise Operator(AND, OR, NOT, XOR).
ima1 = imread("C:\Users\ASUS\Desktop\IMG2.jpg");
ima2 = imread("C:\Users\ASUS\Desktop\IMG.jpg");
new_size = [360 360];
image1 = imresize(ima1, new_size);
image2 = imresize(ima2, new_size);
figure(0)
imshow(image1);
title('Orignal Image1')
figure(1)
imshow(image2);
title('Orignal Image2')
andoperator = bitand(image1, image2);
oroperator = bitor(image1, image2);
notoperator = bitcmp(image2);
xoroperator = bitxor(image1, notoperator);
figure(2);
imshow(andoperator);
title('AND');
figure(3);
imshow(oroperator);
title('or');
figure(4);
imshow(notoperator);
title('not');
figure(5);
imshow(xoroperator);
title('xor');

Binary Image Processing-Dilation and Erosion
a=imread("C:\Users\ASUS\Desktop\IMG2.jpg");
se=imcreatese('cross',3,3);
a1=imdilate(a,se);
a2=imerode(a,se);
figure(1)
imshow(a);
title('Original Image');
figure(2)
imshow(a1);
title('Dilated Image');
figure(3)
imshow(a2);
title('Eroded Image');

Binary Image Processing-Opening and closing
a=imread("C:\Users\ASUS\Desktop\IMG2.jpg");
se=imcreatese('rect',3,3);
a1=imdilate(a,se);
a2=imerode(a1,se);
figure(1)
imshow(a);
title('Original Image');
figure(2)
imshow(a2);
title('Closed Image');
//Code for Opening image
a1=imerode(a,se);
a2=imdilate(a1,se);
figure(3)
imshow(a2);
title('Opened Image');




Colour image processing
img = imread("");
histB = imhist(img(:,:,3), 32);
histG = imhist(img(:,:,2), 32);
histR = imhist(img(:,:,1), 32);
figure;
bar(histB, 'blue');
title('Histogram of Blue Channel');
figure;
bar(histG, 'green');
title('Histogram of Green Channel');
figure;
bar(histR, 'red');
title('Histogram of Red Channel');
R = img;
R(:,:,2:3) = 0;
G = img;
G(:,:,[1 3]) = 0;
B = img;
B(:,:,1:2) = 0;
figure;
imshow(img);
title('Original Image');
figure;
imshow(R);
title('Image with Red Component');
figure;
imshow(G);
title('Image with Green Component');
figure;
imshow(B);
title('Image with Blue Component');

Histogram equalised image
a=imread('');
b=rgb2ntsc(a);
b(:,:,1)=imhistequal(b(:,:,1));
c=ntsc2rgb(b);
figure(1)
imshow(a)
title('Original Image')
figure(2)
imshow(c)
title('Histogram equalised Image')
RGB image
RGB=imread('');
a1=RGB;
a2=RGB;
a3=RGB;
a1(:,:,1)=0;
a2(:,:,2)=0;
a3(:,:,3)=0;
figure(1)
imshow(RGB)
title('Original Image')
figure(2)
imshow(a1)
title('Image with separating Red Component')
figure(3)
imshow(a2)
title('Image with separating Green Component')
figure(4)
imshow(a3)
title('Image with separating Blue Component')

Histogram of gray image
a=imread('’);
[count1, cells]=imhist(a(:,:));
figure(1);plot(count1)
b=imhistequal(a(:,:))
figure(2)
imshow(b)
figure(3)
imshow(a)
title('Original Image')
[count, cells]=imhist(b(:,:));
figure(4);plot(count)








