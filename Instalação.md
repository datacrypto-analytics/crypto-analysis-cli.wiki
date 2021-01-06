


<h2><b>Instalação/Installation</b></h2>


Download and install Anaconda Project

- [anaconda.com](https://www.anaconda.com/products/individual#Downloads)

-----
- Download

`~$ git clone https://github.com/datacrypto-analytics/crypto-analysis-cli.git`


`~$ cd crypto-analysis-cli`

`~$ cd algo`

-----
- Abrir `datacrypto-analytics_sentimento.py ` e alterar as seguintes linhas:
- Open `datacrypto-analytics_sentimento.py` and change the following lines:

`13 consumer_key = 'SUA API KEY TWITTER'`

`14 consumer_secret = 'SUA API SECRET KEY TWITTER'`

`15`
 
`16 access_token = 'SEU ACCESS TOKEN'`
 
`17 access_token_secret = 'SEU ACCESS TOKEN'`


------

<h4>Instalar dependências necessárias/Install required dependencies </h4>


- Instalar Requeriments.txt

`~$ pip install -r requirements.txt`


- NumPy

`~$ pip install numpy`

- Tweepy

`~$ pip install tweepy`

- Textblob

`~$ pip install textblob`


- PYTHON-BINANCE

`~$ pip install python-binance`

-------

<h4>Iniciar algoritmo/Run algorithms</h4>


`~$ python regressao-linear.py`

`~$ python num-trades-binance-spot.py`

`~$ python datacrypto-analytics_sentimento.py`


