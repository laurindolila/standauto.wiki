# Cheat sheet Git
| Comando | Para quê |
|---------|----------|
| `git status` | Ver o que mudou |
| `git add ficheiro` | Preparar um ficheiro para o commit |
| `git commit -m "msg"` | Guardar uma "fotografia" do código |
| `git push` / `git pull` | Enviar / trazer do GitHub |
| `git switch -c ramo` | Criar e mudar para um ramo novo |
| `git branch -a` | Listar todos os ramos |
| `git merge develop` | Juntar o develop ao ramo atual |
| `git log --oneline --graph --all` | Ver o histórico em árvore |
| `git diff` | Ver as diferenças ainda não guardadas |
| `git commit --amend` | Alterar o último commit (antes do push) |

## Resolver um conflito
1. `git merge develop` → aparece `CONFLICT`
2. No VS Code: **Accept Both Changes** (ou editar à mão)
3. Testar → `git add ficheiro` → `git commit` → `git push`