# Como começar
1. Configurar o Git (uma vez por computador):
```bash
git config --global user.name "O Teu Nome"
git config --global user.email "email-do-github@exemplo.com"
git config --global init.defaultbranch main
```
2. Clonar e executar:
```bash
git clone https://github.com/laurindolila/standauto.git
cd standauto
python main.py
```
3. Gerar a documentação:
```bash
python -m pip install sphinx sphinx-rtd-theme
python -m sphinx -b html docs docs/_build/html
```