# Upgrade de versão do Ubuntu no WSL

Roteiro testado no upgrade 18.04 -> 20.04. O mesmo procedimento vale para cada salto de LTS.

> **Para quem é este guia:** esta documentação é para quem quer **fazer o upgrade** do Ubuntu que já está instalado no WSL.
>
> Se você quer **instalar do zero**, direto, uma versão nova (ou a mais recente), use a documentação oficial da Microsoft: [Como instalar o Linux no Windows com o WSL](https://learn.microsoft.com/en-us/windows/wsl/install).
>
> Para ver a versão do próprio WSL (PowerShell): `wsl --version`. Para ver se cada distro roda em WSL 1 ou 2 (coluna `VERSION`): `wsl --list --verbose`.
>
> Se preferir vídeo, a Jakeliny Gracielly mostra o WSL e como deixar o terminal produtivo em [Estilizando o nosso terminal para produtividade](https://www.youtube.com/watch?v=gn7PHkYLDZU) (Rocketseat, Root 16). O vídeo é antigo e alguns passos podem ter mudado, então confira na documentação da Microsoft.

## Caminho das LTS

Não dá para pular versões. Sobe um degrau de cada vez:

```
18.04 -> 20.04 -> 22.04 -> 24.04 -> 26.04
```

Alternativa mais limpa quando o WSL está vazio: instalar um Ubuntu novo em paralelo (PowerShell):

```powershell
wsl --install -d Ubuntu-24.04
```

## Antes de começar

1. Faça backup do que for importante (no PowerShell do Windows):

   ```powershell
   wsl --export Ubuntu-18.04 C:\backup\ubuntu-backup.tar
   ```

   Troque o nome pelo da sua distro (`wsl --list --verbose`).

2. Confira a versão atual (dentro do Ubuntu):

   ```bash
   cat /etc/os-release
   ```

   ![Versão atual: Ubuntu 18.04.6 (Bionic Beaver)](assets/01-versao-atual.png)

3. Confira se a distro está em WSL2 (PowerShell):

   ```powershell
   wsl --list --verbose
   ```

4. Libere o upgrade para versões LTS. O arquivo vem com `Prompt=never` por padrão no WSL.

   ```bash
   sudo nano /etc/update-manager/release-upgrades
   ```

   Troque `Prompt=never` por `Prompt=lts`. Salve com Ctrl+O, Enter, e saia com Ctrl+X.

   Atalho sem editor:

   ```bash
   sudo sed -i 's/Prompt=never/Prompt=lts/' /etc/update-manager/release-upgrades
   ```

   Para conferir como o arquivo deve ficar:

   ```bash
   cat /etc/update-manager/release-upgrades
   ```

   ![Arquivo release-upgrades com Prompt=lts](assets/04-release-upgrades-lts.png)

   Obs.: o upgrade pode reinstalar esse arquivo com o valor padrão. Confira de novo antes do próximo salto.

## Sequência de comandos (repetir a cada salto)

```bash
sudo apt update
sudo apt full-upgrade
sudo apt autoremove
sudo do-release-upgrade
```

Saída esperada do `apt update` antes do upgrade:

![apt update com 16 pacotes para atualizar](assets/05-apt-update.png)

Se o `do-release-upgrade` disser "install available updates first", rode de novo os três primeiros comandos:

![do-release-upgrade pedindo para atualizar os pacotes antes](assets/06-atualizar-antes.png)

## Respostas para as telas do upgrade

| Tela | O que fazer |
|---|---|
| Continue? [yN] | `y` e Enter |
| Porta extra SSH (1022) | aceitar |
| Restart services during package upgrade | `Yes` |
| Configuração modificada (ex.: sshd_config) | `keep the local version currently installed` |
| LXD canal 3.0 ou 4.0 | escolher o mais novo (4.0) |
| Remove obsolete packages? | `y` |
| Restart required / Continue [yN] | **`n`** (no WSL não se reinicia por aqui) |

Reiniciar serviços durante o upgrade: escolha `Yes`.

![Tela do libc6: reiniciar serviços sem perguntar](assets/07-dialogo-libc6.png)

Arquivo de configuração modificado: mantenha a versão local.

![Tela do openssh-server: keep the local version](assets/08-dialogo-sshd-config.png)

Pacotes obsoletos: responda `y`.

![Remover 64 pacotes obsoletos](assets/09-remover-obsoletos.png)

Restart required: responda **`n`**. Se aparecer "Command detached from window", o upgrade terminou. Aperte `x`.

![Upgrade completo, restart respondido com n](assets/10-reiniciar-n.png)

Dicas durante o upgrade:

- Não gire a rodinha do mouse no terminal: ela vira setas e aparece `^[[A` na tela.
- Não feche a janela nem desligue o computador. O processo usa `screen` e demora.

## Depois do upgrade

1. No PowerShell do Windows:

   ```powershell
   wsl --shutdown
   ```

2. Abra o Ubuntu de novo e confira:

   ```bash
   cat /etc/os-release
   ```

   ![Versão depois do upgrade: Ubuntu 20.04.6 (Focal Fossa)](assets/11-versao-20-04.png)

> Se for subir mais um degrau, repita a sequência de comandos acima.

> Abaixo estão listadas as versões seguintes, até a 26.04. O projeto não para no 20.04: a cada degrau, repita a sequência e confira o resultado com `cat /etc/os-release`.

### Próximos degraus (até a 26.04)

As telas abaixo são ilustrativas: mostram como o `cat /etc/os-release` deve aparecer depois de cada upgrade. Só a tela do 20.04 acima veio do upgrade feito de verdade. Os números de ponto (por exemplo 22.04.5) mudam com as atualizações do Ubuntu.

**22.04 LTS, Jammy Jellyfish**

![Ilustração: Ubuntu 22.04 LTS (Jammy Jellyfish)](assets/16-versao-22-04.png)

**24.04 LTS, Noble Numbat**

![Ilustração: Ubuntu 24.04 LTS (Noble Numbat)](assets/17-versao-24-04.png)

**26.04 LTS, Resolute Raccoon**

![Ilustração: Ubuntu 26.04 LTS (Resolute Raccoon)](assets/18-versao-26-04.png)

## Problemas comuns

- **"Prompt is set to never, so upgrading is not possible"**: edite `/etc/update-manager/release-upgrades` (passo 4 acima).

  ![Mensagem de Prompt=never](assets/03-prompt-never.png)

- **`lsb_release: command not found`**: use `cat /etc/os-release` ou `sudo apt install lsb-release`.
- **`nano: command not found`**: `sudo apt install nano`, ou use o `sed` do passo 4.
- **Comando não encontrado por espaço faltando**: `cat /etc/os-release` precisa de espaço depois do `cat`. Hífen em `os-release`, `do-release-upgrade` e `full-upgrade`.

  ![Erros por espaço faltando e letras trocadas](assets/02-erro-espaco-faltando.png)

- **Erro 404 em repositórios no `apt update`**: versão fora de suporte. Considere instalar uma distro nova em paralelo.

## Verificações úteis

```bash
python3 --version        # Python do sistema
docker ps -a             # containers continuam listados?
docker volume ls         # volumes continuam lá?
```

O Anaconda fica na pasta home e normalmente sobrevive ao upgrade. Os containers Docker não dependem da versão do Ubuntu.

Para conferir o Anaconda depois do upgrade:

```bash
python -V
conda --version
conda env list
```

![Anaconda funcionando: Python 3.13.5 e conda 25.5.1](assets/12-conda-ok.png)

## Anaconda: ativar, desativar e ver o status

Se você respondeu `yes` ao `conda init` na instalação, toda guia nova do Ubuntu já abre com `(base)` no começo do prompt.

Sair do ambiente e voltar para o base:

```bash
conda deactivate
conda activate base
```

Para saber se está dentro ou fora de um ambiente, sem depender do `(base)` no prompt:

```bash
conda info                 # veja "active environment" e "shell level"
conda env list             # o ambiente ativo aparece com asterisco
echo $CONDA_DEFAULT_ENV    # nome do ambiente ativo (vazio se não houver)
```

No `conda info`, fora de qualquer ambiente aparece `active environment : None` e `shell level : 0`. Dentro do base aparece `base` e `1`.

![Saída do conda info com o base ativo](assets/13-conda-info.png)

## Anaconda: criar e trocar de ambiente

Em vez de instalar tudo no `base`, crie um ambiente para cada projeto:

```bash
conda create -n meu-ambiente python=3.13
```

O `conda create` só cria o ambiente, não entra nele. Ao final ele mostra como ativar e desativar:

![Criando o ambiente com conda create](assets/14-conda-criar-ambiente.png)

Para entrar no ambiente novo:

```bash
conda activate meu-ambiente
```

Não precisa desativar o `base` antes: o `conda activate` troca direto de ambiente, e o nome entre parênteses no prompt muda. Para voltar:

```bash
conda deactivate          # volta para o base
conda activate base       # também volta para o base
```

O `conda env list` mostra qual ambiente está ativo: é o que tem o asterisco. Veja o asterisco mudando de lugar a cada troca:

```bash
conda env list
conda activate meu-ambiente
conda env list
conda deactivate
conda env list
```

![Asterisco do conda env list acompanhando o ambiente ativo](assets/15-conda-trocar-ambiente.png)

## Suporte das versões (referência)

| Versão | Suporte padrão até |
|---|---|
| 18.04 | maio/2023 |
| 20.04 | maio/2025 |
| 22.04 | abril/2027 |
| 24.04 | 2029 |
| 26.04 | 2031 |

Ubuntu Pro (gratuito para uso pessoal) estende as atualizações de segurança (ESM).
