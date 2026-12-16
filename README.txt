SUPER TRUNFO: MEMES - VERSAO CORRIGIDA

COMO EXECUTAR NO WINDOWS
1. Abra o terminal dentro desta pasta.
2. (Opcional) Crie um ambiente virtual:
   py -m venv .venv
   .venv\Scripts\activate
3. Instale as dependencias:
   py -m pip install -r requirements.txt
4. Inicie o site:
   py app.py
5. Abra no navegador:
   http://127.0.0.1:5000

O QUE FOI CORRIGIDO E ACRESCENTADO
- Corrigida a rota do formulario de criacao de cartas.
- Unificado o nome do campo de imagem: as cartas usam "img".
- A pagina inicial mostra as cartas cadastradas dinamicamente.
- O resultado do duelo aceita somente os tres atributos do jogo.
- Os valores dos atributos sao validados entre 0 e 100.
- As cartas criadas ficam salvas em cartas.json, mesmo depois de fechar o servidor.
- Nomes repetidos recebem uma chave diferente, sem apagar cartas existentes.
- O formulario permite enviar uma imagem PNG, JPG, JPEG ou WEBP de ate 5 MB.
- Se uma imagem antiga nao estiver na pasta static/images, aparece uma imagem alternativa.
- Corrigida a classe de raridade lendaria e adicionada a animacao que faltava no CSS.

IMAGENS
As imagens antigas citadas nas cartas originais nao foram encontradas entre os arquivos publicos que consegui consultar do repositorio. Por isso, o projeto inclui uma imagem alternativa. Para recuperar as imagens originais, coloque os arquivos na pasta static/images mantendo os nomes:
- para nossa alegria 1.png
- para nossa alegria.png

As novas imagens enviadas pelo formulario sao guardadas automaticamente em static/images.

CONFIGURACAO DO VS CODE
A pasta .vscode acompanha o projeto e inclui:
- launch.json: configuracao para iniciar e depurar o app.py pelo painel Run and Debug.
- tasks.json: tarefas para instalar as dependencias e executar o projeto.
- settings.json: configuracoes basicas do Python e do editor.
- extensions.json: recomendacao das extensoes Python e Pylance.

Para usar: abra a pasta do projeto no VS Code, instale as extensoes recomendadas, instale as dependencias e selecione "Executar Super Trunfo (Flask)" no painel Run and Debug.
