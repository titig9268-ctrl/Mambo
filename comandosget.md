Iniciar repositório git
git init

Configurações iniciais
git config --global user.name "Nome"
git config --global user.email "Email"

Adicionar mudanças no pacote
git add .

Fechar pacote e salvar no histórico
git commit -m "Mensagem"

Verificar status do repositório
git status

Mostrar histórico de commits
git log

Vincular com respositório online
git remote add origin <link>

Verificar vínculo online
git remote -v

Atualizar vínculo com respositório online
git remote set-url origin <link>

Subir atualizações online
git push

Subir atualizações online com branch nova
git push --set-upstream origin <nome da branch>

Clonar repositório
git clone <link>

Baixar atualizações
git pull