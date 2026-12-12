<div align="center">

# 📦 Estoque CLI

**Sistema de gerenciamento de estoque no terminal, com Python e SQLite**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Dependências](https://img.shields.io/badge/Depend%C3%AAncias-nenhuma-2EA44F?style=for-the-badge)

[Funcionalidades](#-funcionalidades) •
[Como rodar](#-como-rodar) •
[Estrutura](#-estrutura-do-projeto) •
[Decisões técnicas](#-decisões-técnicas) •
[Próximos passos](#-próximos-passos)

</div>

---

Permite cadastrar, consultar, buscar, editar e remover produtos, além de gerar um
relatório com o valor total em estoque. Projeto desenvolvido para praticar
organização de código em camadas, acesso a banco de dados relacional e
tratamento de erros em Python.

## ✨ Funcionalidades

| Opção | Funcionalidade | Descrição |
|:-----:|----------------|-----------|
| 1 | Cadastrar | Nome, quantidade, categoria e preço |
| 2 | Listar | Todos os produtos cadastrados |
| 3 | Editar | Campos em branco mantêm o valor atual |
| 4 | Remover | Com confirmação antes de excluir |
| 5 | Buscar | Por parte do nome ou da categoria |
| 6 | Relatório | Subtotal por produto e valor total em estoque |
| 7 | Sair | Encerra o programa |

### Exemplo do relatório

```text
Produto               Qtd       Preço      Subtotal
Lapis                   5      R$2,50       R$12,50
Caneta                  3      R$1,50        R$4,50
Valor total em estoque: R$17,00
```

### Validações

- Nome e categoria não aceitam valores vazios ou puramente numéricos
- Quantidade e preço não aceitam valores negativos
- Preço aceita vírgula ou ponto como separador decimal (`10,50` ou `10.50`)
- `nan` e `inf` são recusados
- Entradas inválidas repetem a pergunta em vez de encerrar o programa

## 🚀 Como rodar

Só é necessário ter o **Python 3.10 ou superior** (o projeto usa `match/case`).

```bash
git clone https://github.com/arturfaleirosdev/estoque-cli
cd estoque-cli
python menu.py        # no Linux ou macOS: python3 menu.py
```

O banco de dados (`estoque.db`) é criado automaticamente na primeira execução,
na mesma pasta do código.

## 📁 Estrutura do projeto

```text
menu.py          Interface de terminal: menus, entrada e exibição
repositorio.py   Acesso ao banco: todo o SQL do projeto está aqui
validacoes.py    Regras de validação e formatação
```

Cada arquivo tem uma responsabilidade única. O `menu.py` nunca escreve SQL, e as
regras de validação não imprimem nada na tela.

## 🧠 Decisões técnicas

### SQLite em vez de MySQL

O sistema é local e de usuário único, o que não justifica um servidor de banco
de dados. O SQLite já acompanha o Python, então o projeto roda com um único
comando, sem instalação, usuário ou credenciais.

Como todo o SQL está isolado em `repositorio.py`, migrar para MySQL ou
PostgreSQL ficaria concentrado nesse arquivo.

### Validação separada da interface

As funções `validar_*` recebem texto e devolvem o valor convertido, ou levantam
`ValueError` com uma mensagem legível. Elas não chamam `input()` nem `print()`,
então podem ser testadas sozinhas e reaproveitadas em uma interface web ou API.
A função `pedir()` é a ponte: pergunta, delega a validação e repete em caso de
erro.

### Preço armazenado como número

O preço é gravado como valor numérico (`10.5`) e formatado apenas na exibição
(`R$10,50`). Isso permite somar e comparar direto no banco, como no relatório de
valor total.

### Consultas parametrizadas

Os valores vão sempre em uma tupla separada, nunca concatenados no SQL. Isso
impede SQL injection.

```python
conexao.execute("SELECT * FROM produtos WHERE id = ?", (id_produto,))
```

### Conexões fechadas

`with sqlite3.connect()` apenas confirma a transação, sem fechar a conexão. Por
isso o projeto usa `contextlib.closing`.

### Restrições no banco

A tabela define `CHECK (estoque >= 0)` e `CHECK (preco >= 0)`, garantindo a
integridade mesmo em inserções feitas fora da aplicação. O `id` usa
`AUTOINCREMENT`, que não reutiliza identificadores de produtos removidos.

## 🗺️ Próximos passos

- [x] Busca de produtos por nome e categoria
- [x] Relatório de valor total em estoque
- [ ] Testes automatizados das regras de validação com `pytest`
- [ ] Listagem de produtos em formato de tabela
- [ ] Versão web com API em Flask, HTML e CSS

## 👤 Autor

**Artur Faleiros** · [@arturfaleirosdev](https://github.com/arturfaleirosdev)
