# Fluxo de trabalho Git (Git Flow)
| Ramo | Para quê |
|------|----------|
| `main` | Só versões estáveis (v1.0). Ninguém faz push direto. |
| `develop` | Integração do trabalho. Só recebe código por Pull Request. |
| `feature/<nome>` | Uma funcionalidade por ramo, criado a partir do `develop`. |
| `release/<versão>` | Preparar uma versão antes de ir para o `main`. |
| `hotfix/<nome>` | Corrigir um erro urgente que já está no `main`. |

## Regras da equipa
1. Criar sempre o ramo a partir do `develop` atualizado.
2. Commits pequenos, com mensagem clara e o número do issue: `(#5)`.
3. Antes de cada commit: `git branch --show-current`.
4. Abrir Pull Request para o `develop` e pedir revisão a um colega.
5. Merge com *merge commit*. **Nenhum ramo é apagado.**

## Passos de uma funcionalidade
```bash
git switch develop
git pull
git switch -c feature/nova-funcionalidade
git add ficheiro.py
git commit -m "Descrição da alteração (#N)"
git push -u origin feature/nova-funcionalidade
```