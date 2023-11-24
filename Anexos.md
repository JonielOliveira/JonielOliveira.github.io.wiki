***

**Arquivo – Requirements.txt:**
Utilizado para armazenar as informações ralativas as dependências necessárias para a instalação de um determinado módulo. Nesse projeto foi necessário a instalação de 3 módulos: Flask, Markdown2 e Frozen-Flask. Para a instalação desses módulos pode-se utilizar os seguintes comandos:

`pip install Flask`

`pip install markdown2`

`pip install Frozen-Flask`

Após a instalação desses módulos as dependências podem ser armazenadas no arquivo "requirements.txt" utilizando o seguinte comando:

`pip freeze > requirements.txt`

Deste modo, pode-se fazer a mesma instalação futuramente dos 3 módulos apenas usando o arquivo "requirements.txt". Isso é muito útil para criar o processo de deploy. O comando para a instalação por meio do arquivo "requirements.txt" é o seguinte:

`pip install -r requirements.txt`
  
O arquivo "requirements.txt" do projeto ficou da seguinte forma:

`blinker==1.7.0 #Flask`

`click==8.1.7 #Flask`

`colorama==0.4.6 #Flask`

`flask==3.0.0 #Flask`

`frozen-flask==1.0.1 #Frozen-Flask`

`importlib-metadata==6.8.0 #Flask`

`itsdangerous==2.1.2 #Flask`

`Jinja2==3.1.2 #Flask`

`markdown2==2.4.10 #Markdown2`

`MarkupSafe==2.1.3 #Flask`

`werkzeug==3.0.1 #Flask`

`zipp==3.17.0 #Flask`

***