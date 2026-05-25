# automacao_git_ssh_e_github
Esta documentação descreve o procedimento de provisionamento de credenciais Git em ambientes Linux baseados em múltiplas distribuições, utilizando o protocolo Ed25519 para criptografia de chave pública e a GitHub CLI (gh) para gerenciamento de identidade.

## Intruções de uso

1. Se você estiver no Debian 13 (Trixie), sempre dê a permissão de `sudo` para seu usuário local para poder rodar o script corretamente. Se rodar o script com o usuário `root`, ele não vai funcionar. Para dar permissão de `sudo` ao seu usuário local no Debian, execute o comando no terminal usando o usuário `root`:

```bash
usermod -aG sudo nome_do_seu_usuário
```

`usermod`: É o comando principal utilizado para modificar as configurações ou propriedades de uma conta de usuário no sistema.

`-a` (append / anexar): É a opção para adicionar. Isso é crucial: ele garante que o usuário seja acrescentado ao novo grupo sem ser removido dos grupos aos quais já pertence.

`-G` (Groups / Grupos): Indica que você está especificando um ou mais grupos suplementares para o usuário. (As flags -a e -G são quase sempre usadas juntas na forma -aG).

`sudo`: É o nome do grupo que possui permissões de superusuário. Membros deste grupo podem executar comandos restritos com privilégios de administrador, bastando digitar a palavra sudo antes dos comandos. (Nota: em sistemas baseados em Red Hat/CentOS, esse grupo geralmente se chama wheel em vez de sudo).

`nome_do_usuário`: É o login exato do usuário que receberá esses privilégios (você deve substituir isso pelo nome real da conta, como joao, maria, etc.).

3. Os números para realizar a autenticação que pedem no navegar está no seu terminal, ele aparece listado lá antes de abrir a página web sozinha no seu navegador web. Exemplo de como fica:

```
? Title for your SSH key: debian-gnome-13
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: 5988-4F56
```
