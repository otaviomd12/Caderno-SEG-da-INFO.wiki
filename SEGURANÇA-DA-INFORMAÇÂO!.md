## linha comando linux

# Comandos Básicos

# cd [diretório]

Descrição
Este comando permite ao usuário mudar o diretório de trabalho. A mudança de diretório pode ser feita de forma sequencial (de diretório pai para diretório filho ou vice-versa) ou pode ser feita de forma aleatória (de um diretório qualquer para outro diretório qualquer).

Exemplos
São exemplos de uso deste comando:

Para ir para o seu diretório home, digite
cd

ou

cd ~/

Para ir para o diretório raiz do Linux, digite
cd /

Para ir para um diretório filho do diretório atual, digite
cd nome-do-diretório

Para ir para o diretório pai do diretório atual, digite
cd ..

Para ir para um diretório do mesmo nível (diretório irmão) do diretório atual, digite
cd ../nome-do-diretório

Para voltar ao último diretório visitado antes do diretório atual, digite
cd –

você pode também fornecer o caminho completo do diretório para onde quer ir. Por exemplo,
cd /usr/lib

# MKDIR:

Criando um diretório na pasta atual:
Vamos supor que você esteja trabalhando em um projeto e precisa criar uma nova pasta para armazenar alguns arquivos relacionados a ele.

Plataforma OneBitCode PRO
Para criar um novo diretório na pasta atual, basta digitar o seguinte comando no terminal:

mkdir nome_da_pasta
Por exemplo, se você deseja criar um novo diretório chamado “projeto”, basta digitar:

mkdir projeto
Isso criará um novo diretório chamado “projeto” dentro da pasta atual.

Criando um diretório em um caminho específico
Se você precisar criar um diretório em um caminho específico no sistema de arquivos, basta digitar o caminho completo do diretório junto com o nome do novo diretório que você deseja criar.

Por exemplo, se você deseja criar um diretório chamado “backup” dentro da pasta “/home/usuario”, basta digitar:

mkdir /home/usuario/backup
Isso criará um novo diretório chamado “backup” dentro da pasta “/home/usuario”.

Criando vários diretórios ao mesmo tempo
Agora, se você precisar criar vários diretórios de uma só vez, basta separar os nomes dos diretórios por espaço na linha de comando.

Por exemplo, se você deseja criar três novos diretórios chamados “fotos”, “documentos” e “videos”, basta digitar:

mkdir fotos documentos videos
Isso criará os três novos diretórios dentro da pasta atual.

Criando diretórios com permissões personalizadas
Se você precisar criar um diretório com permissões personalizadas, basta utilizar as opções do comando mkdir.

Por exemplo, se você deseja criar um diretório com permissão de leitura, gravação e execução para o proprietário e apenas permissão de leitura para outros usuários, basta digitar:

Livros de Programação
mkdir -m 755 nome_do_diretorio
Isso criará um novo diretório chamado “nome_do_diretorio” com as permissões especificadas.

