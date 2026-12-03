# Script de Provisionamento de Ambiente

Script em Bash que prepara uma máquina Linux recém-formatada para trabalhar com GitHub via SSH e baixa automaticamente os repositórios de estudo na pasta de documentos.

## O que o script faz

1. Detecta o sistema operacional e instala `git` e `gh` (GitHub CLI)
2. Configura nome e e-mail globais do Git
3. Gera uma chave SSH Ed25519 (se ainda não existir)
4. Inicia o agente SSH e adiciona a chave
5. Autentica no GitHub pelo terminal (`gh auth login`)
6. Valida a conexão SSH com o GitHub
7. Descobre a pasta `Documents` ou `Documentos`
8. Clona os repositórios, pulando os que já existem

## Sistemas compatíveis

| Sistema | Gerenciador usado | Observação |
|---|---|---|
| Bazzite (e outros Fedora Atomic) | `rpm-ostree` / Homebrew | Pode pedir reinício |
| Fedora Workstation | `dnf` | |
| Ubuntu, Mint, Lubuntu | `apt` | `gh` disponível nas versões atuais |
| Debian | `apt` | `gh` disponível no Debian 12 ou mais novo |

> Em versões antigas (Debian 11, Ubuntu 20.04 ou anteriores), o pacote `gh` não está nos repositórios padrão e a instalação automática pode falhar.

## Repositórios clonados (exemplo para repositórios pessoais meus, altere para sua necessidade)

- `contivenv/Vault_tecnologias_guilherme`
- `contivenv/pos-ciber-usp`
- `contivenv/CompTIA-Security-`

Para adicionar ou remover repositórios, edite a lista `REPOS` no topo do script.

## Como executar

1. Salve o script como `provisionar.sh`.
2. Dê permissão de execução:

   ```bash
   chmod +x provisionar.sh
   ```

3. Execute **sem `sudo`** (o script chama `sudo` sozinho quando precisa):

   ```bash
   ./provisionar.sh
   ```

4. Durante a execução, será preciso:
   - digitar a senha de administrador (instalação de pacotes);
   - seguir o fluxo do `gh auth login`: abrir o link no navegador e digitar o código (Device Code) exibido no terminal.

### No Bazzite

Se faltar `git` ou `gh` e eles forem instalados via `rpm-ostree`, o script avisa e encerra. Nesse caso:

1. Reinicie o computador.
2. Execute o script novamente. Dessa vez ele segue direto para a configuração.

## Como funciona (detalhes)

### Detecção do sistema

O script testa, nesta ordem: `rpm-ostree` (sistemas atômicos), `apt` (Debian/Ubuntu) e `dnf` (Fedora). A ordem importa: o `rpm-ostree` vem primeiro para que o Bazzite não caia no ramo do `dnf`.

### Chave SSH

- Tipo: Ed25519, salva em `~/.ssh/id_ed25519`.
- Se a chave já existir, ela é reaproveitada, nunca sobrescrita.
- A chave é criada **sem passphrase** (`-N ""`) para manter o script automático.

### Validação da conexão

O script executa `ssh -T git@github.com` e procura a frase `successfully authenticated` na resposta. Se não encontrar, ele exibe o erro e para, evitando tentar clonar sem acesso.

### Pasta de destino

1. Usa `xdg-user-dir DOCUMENTS`, que retorna a pasta no idioma do sistema.
2. Se falhar, procura `~/Documentos` e depois `~/Documents`.
3. Se nenhuma existir, cria `~/Documents`.

### Clonagem

Para cada repositório da lista, o script verifica se a pasta com `.git` já existe. Se existir, pula. Se não, executa `git clone`. Uma falha em um repositório não interrompe os demais.

## Configurações

No topo do script:

```bash
EMAIL="seu-email@exemplo.com"
NOME="Seu Nome"
KEY_PATH="$HOME/.ssh/id_ed25519"
```

## Segurança

- A chave privada sem passphrase dá acesso à sua conta GitHub a quem copiar o arquivo `~/.ssh/id_ed25519`. Nunca compartilhe esse arquivo.
- Para maior proteção, gere a chave com passphrase (remova `-N ""` do `ssh-keygen`; o script passará a pedir a senha).
- O script usa `StrictHostKeyChecking=accept-new`: aceita automaticamente o servidor do GitHub na primeira conexão, mas recusa se a identidade dele mudar depois.

## Solução de problemas

| Problema | Causa provável | O que fazer |
|---|---|---|
| `gh: command not found` após instalar | Bazzite: pacote só vale depois do reinício | Reinicie e rode de novo |
| `Falha na validação SSH` | Chave não registrada no GitHub | Refaça `gh auth login` ou adicione a chave em GitHub > Settings > SSH keys |
| `Permission denied (publickey)` | Agente SSH sem a chave | Rode `ssh-add ~/.ssh/id_ed25519` |
| Pacote `gh` não encontrado (apt) | Versão antiga do Debian/Ubuntu | Instale o `gh` pelo repositório oficial do GitHub |

## Verificação antes de rodar

Para checar erros de sintaxe sem executar nada:

```bash
bash -n provisionar.sh
```
