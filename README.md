# TECHFLOW CORE – Gerenciador de Demandas

## 1. Sobre o projeto

O TechFlow Core é um sistema desenvolvido em Python no formato CLI (Interface de Linha de Comando), com o objetivo de organizar e gerenciar demandas de uma empresa.

O sistema permite cadastrar, consultar, listar, atualizar e excluir demandas, além de trabalhar com prioridades, informações de localização e valores estimados.

## 2. Objetivo

Facilitar o gerenciamento de solicitações, centralizando informações e permitindo maior organização e controle das demandas.

## 3. Tecnologias utilizadas

- Python 3
- Visual Studio Code
- Terminal
- APIs REST
- JSON
- Biblioteca urllib.request
- Biblioteca json

## 4. Funcionalidades

- Cadastro de demandas.
- Listagem de demandas.
- Consulta por identificador.
- Atualização de informações.
- Exclusão de demandas.
- Classificação por prioridade.
- Consulta de informações de CEP utilizando ViaCEP.
- Conversão de valores entre reais e dólares utilizando API cambial.
- Tratamento de erros e entradas inválidas.

## 5. Estrutura do projeto

```text
TECHFLOW_CORE/
│
├── gerenciador_demandas.py
├── utils.py
├── integracoes_api.py
├── TESTES.md
└── README.md
```

*Observação: a estrutura deve ser ajustada conforme os arquivos realmente existentes no projeto.*

## 6. Requisitos para execução

- Python 3 instalado.
- Visual Studio Code ou outro editor.
- Acesso ao terminal.
- Conexão com a internet para utilizar as APIs externas.

## 7. Como executar

1. Abra a pasta do projeto no Visual Studio Code.
2. Abra o terminal integrado.
3. Acesse a pasta do projeto.
4. Execute:

```bash
python gerenciador_demandas.py
```

Caso seu computador utilize o comando `python3`, execute:

```bash
python3 gerenciador_demandas.py
```

## 8. Segurança e tratamento de erros

O sistema utiliza mecanismos de tratamento de exceções para lidar com entradas inválidas, falhas de conexão e possíveis problemas durante as consultas às APIs.

## 9. Testes

Os testes funcionais estão documentados no arquivo TESTES.md, contendo os cenários utilizados para verificar as funcionalidades do sistema.

## 10. Considerações finais

O TechFlow Core foi desenvolvido como atividade prática da Unidade Curricular Desenvolvimento de Sistemas I, aplicando conceitos de lógica de programação, modularização, integração de APIs, organização de código e boas práticas em Python.

**Desenvolvedor:** Daniel Santos
**Instituição:** SENAI  
**Projeto:** TechFlow Core.