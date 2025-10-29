Projeto 2 — Gerenciamento de Arquivos
Descrição

Este é um projeto simples em Python que implementa um sistema de gerenciamento de arquivos. Ele permite cadastrar, listar e excluir registros em um arquivo de texto usando a função open() do Python.

Funcionalidades

Adicionar registro ✏️: Permite adicionar um novo registro ao arquivo.

Listar registros 📄: Exibe todos os registros armazenados no arquivo.

Excluir registro ❌: Remove um registro específico do arquivo.

Requisitos

Python 3.8 ou superior.

Estrutura de Arquivos

O projeto possui a seguinte estrutura:

/Projeto-2
│
├── arquivo_manager.py  # Arquivo principal com a lógica de gerenciamento
└── dados.txt           # Arquivo de dados (será criado automaticamente, se não existir)

Execução

Para rodar o projeto, basta executar o arquivo arquivo_manager.py no seu terminal. O script irá gerenciar o arquivo dados.txt, que será criado automaticamente caso não exista.

python arquivo_manager.py

Observações

O arquivo dados.txt será criado automaticamente se não existir na primeira execução.

As operações são feitas diretamente no arquivo dados.txt, que pode ser editado manualmente caso necessário.

O script oferece um menu interativo para escolher qual operação realizar (adicionar, listar ou excluir registros).
