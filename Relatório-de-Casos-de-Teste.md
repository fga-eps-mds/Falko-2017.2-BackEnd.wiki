## Histórico de Revisões

| Data | Versão | Descrição | Autor |
--------- | ------ | ------- | -------
27/09/2017 | 0.1| Criação do documento | Daniel Oda |
27/09/2017 | 0.2| Atualização do documento | Pedro Kelvin e Vinícius Cantuária |
------------------------------------

## 1. UC01 - Realizar Login

| Casos de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| :-------------:|:-------:|:-------------------|:-----------------|:------:|
| TC 01 - Usuário Válido | Tentativa de login com campos válidos | Login realizado com sucesso | Login realizado com sucesso | OK |
| TC 02 - Usuário Inválido | Tentativa de login com campos inválidos | Falha ao realizar login | Falha ao realizar login | OK |

## 2. UC02 - Manter Usuário

| Casos de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| :-------------:|:-------:|:-------------------|:-----------------|:------:|
| TC 03 - Usuário Cadastrado com Sucesso | Os campos para cadastro foram preenchidos de forma válida | Usuário cadastrado com sucesso | Usuário cadastrado com sucesso | OK |
| TC 04 - Falha ao Cadastrar Usuário | Os campos para cadastro foram preenchidos de forma inválida | Falha ao cadastrar usuário | Falha ao cadastrar usuário | OK |
| TC 05 - Edição de Usuário feita com sucesso | Os campos para edição foram preenchidos de forma válida | Informações de usuário editadas com sucesso | Informações de usuário editadas com sucesso | OK |
| TC 05 - Falha na Edição de Usuário | Os campos para edição foram preenchidos de forma inválida | Falha ao alterar informações de usuário | Falha ao alterar informações de usuário | OK |

## 3. UC07 - Manter Projeto

| Casos de Teste | Entrada | Resultado Esperado | Resultado Obtido | Status |
| :-------------:|:-------:|:-------------------|:-----------------|:------:|
| TC 01 - Criar Projeto com Sucesso | Os campos para cadastro foram preenchidos de forma válida | Projeto cadastrado com sucesso | Projeto cadastrado com sucesso | OK |
| TC 02 - Falha ao criar projeto | Os campos para cadastro foram preenchidos de forma inválida | Projeto não criado | Projeto não criado | OK |
| TC 03 - Editar projeto com sucesso | Os campos para edição foram preenchidos de forma válida | Projeto editado com sucesso | Projeto editado com sucesso | OK |
| TC 04 - Falha na alteração do projeto | Os campos para edição foram preenchidos de forma inválida | Projeto não editado com sucesso | Projeto não editado com sucesso | OK |
| TC 05 - Excluir projeto com sucesso | Os campos para edição foram preenchidos de forma inválida | Projeto excluido com sucesso | Projeto excluido com sucesso | OK |
