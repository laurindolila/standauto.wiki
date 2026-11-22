# Estrutura do projeto
| Ficheiro | Conteúdo |
|----------|----------|
| `main.py` | Menu principal e ciclo da aplicação |
| `viatura.py` | Classe `Viatura` (matrícula, marca, modelo, ano, preço, estado) |
| `dados.py` | `carregar()` e `guardar()` em `viaturas.json` |
| `operacoes.py` | Registar, listar, editar, eliminar, pesquisar e vender |
| `validacao.py` | Validação de matrícula, texto, ano e preço |
| `docs/` | Documentação Sphinx |

## Estrutura de dados
Cada viatura é guardada em JSON assim:

    {"matricula": "AA-11-BB", "marca": "Renault", "modelo": "Clio",
     "ano": 2019, "preco": 12500.0, "estado": "disponivel"}

O estado pode ser `disponivel` ou `vendida`.