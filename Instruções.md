## Execução local em um ambiente Linux

1. Instale o pacote python3-venv:
   `sudo apt-get install python3-venv`
2. Clone a aplicação:
   `git clone https://github.com/Projeto-de-Software-1/bricademy.git`
3. Dentro do diretório "bricademy" crie um ambiente virtual (os pacotes do projeto serão instalados neste ambiente, evitando instalações indesejadas no seu computador e conflitos com versões de pacotes já instalados)
   `python3 -m venv myvenv`
4. Habilite o ambiente virtual:
   `source ./myvenv/bin/activate`
   > Com isso, no terminal aparecerá (myvenv)
5. Instale as dependências do projeto:
   `pip install -r requirements.pip`
6. Gere o banco de dados:
   `python manage.py migrate`
7. Crie um super-usuário para acessar o sistema:
   `python manage.py createsuperuser`
8. Registre-se no [MapBox](https://account.mapbox.com/auth/signup/) para obter um token (Default public token)
9. No arquivo /bricademy/settings.py configure a variável MAPBOX_TOKEN com o token do MapBox
10. Execute o servidor:
    `python manage.py runserver`
11. Acesse o a pagina de administração:
    > digite no navegador localhost:8000/admin -> logue com o usuário criado no passo 7
12. Crie "subjects" para pode testar a aplicação
    > vá até "subjects" e no canto superior direito clique em add subject e cadastre 1 ou 2 assuntos
13.** Teste o sistema!**
    > Você pode clicar em "viewsite" no canto superior direito da tela admin, ou acessar diretamente localhost:8000 no seu browser
