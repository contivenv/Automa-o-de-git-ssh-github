## Permissão para execução do arquivo bash

Para que o script rode de forma correta, os seguintes passos devem ser feitos:

1. Copiar e colar um script em um arquivo de texto e renomear a extensão do arquivo para bash para reconhecer e executar
2. Dê a permissão para o arquivo ser executado como um "executável" no linux. Isso pode ser feito tanto pela GUI da sua distribuição quanto pelo terminal. Sempre recomendo fazer pelo terminal porque é um meio universal para todas as distribuições linux. No terminal digite o comando:

```
chmod +x nome_que_deu_ao_seu_arquivo.bash
```
`chmod`: Vem de change mode (mudar modo). É o comando principal utilizado para alterar as permissões de acesso (quem pode ler, escrever/editar ou executar) de arquivos e pastas no sistema.

`+x`: É a instrução de permissão. O sinal de mais (+) significa adicionar uma permissão, e o x significa execute (execução). Ou seja, "adicione a permissão de execução".

`nome_que_deu_ao_seu_arquivo.bash`: É o nome exato do arquivo que você está modificando. O final .bash (ou .sh) indica que é um script de shell, mas o comando funciona para qualquer tipo de arquivo que você queira transformar em um executável.
    
## Instruções de uso

1. Se você estiver no Debian 13 (Trixie), sempre dê a permissão de `sudo` para seu usuário local para poder rodar o script corretamente. Se rodar o script com o usuário `root`, ele não vai funcionar. Para dar permissão de `sudo` ao seu usuário local no Debian, execute o comando no terminal usando o usuário `root`:

```bash
usermod -aG sudo nome_do_seu_usuário
```

`usermod`: É o comando principal utilizado para modificar as configurações ou propriedades de uma conta de usuário no sistema.

`-a` (append / anexar): É a opção para adicionar. Isso é crucial: ele garante que o usuário seja acrescentado ao novo grupo sem ser removido dos grupos aos quais já pertence.

`-G` (Groups / Grupos): Indica que você está especificando um ou mais grupos suplementares para o usuário. (As flags -a e -G são quase sempre usadas juntas na forma -aG).

`sudo`: É o nome do grupo que possui permissões de superusuário. Membros deste grupo podem executar comandos restritos com privilégios de administrador, bastando digitar a palavra sudo antes dos comandos. (Nota: em sistemas baseados em Red Hat/CentOS, esse grupo geralmente se chama wheel em vez de sudo).

`nome_do_usuário`: É o login exato do usuário que receberá esses privilégios (você deve substituir isso pelo nome real da conta, como joao, maria, etc.).

2. Os números para realizar a autenticação que pedem no navegar está no seu terminal, ele aparece listado lá antes de abrir a página web sozinha no seu navegador web. Exemplo de como fica:

```
? Title for your SSH key: debian-gnome-13
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: 5988-4F56
```
