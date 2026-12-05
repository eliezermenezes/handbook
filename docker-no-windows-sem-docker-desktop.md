# Docker no Windows sem Docker Desktop

Tutorial para instalar o Docker Engine em uma máquina Windows 11, sem Docker Desktop, usando o WSL2 com uma distribuição Alpine mínima. O comando `docker` roda no Windows e se conecta ao Docker do Alpine por SSH, em `127.0.0.1`.

Validado em dezembro de 2026 com: Windows 11 (build 26300), PowerShell 7.7.0, WSL2, Alpine (versão estável atual), Docker Engine 29.10.1 e Docker Compose 5.8.1.

## Como fica

```
Windows                                   WSL2 (Alpine)
-------                                   -------------
docker.exe  --ssh (127.0.0.1:2222)-->     sshd --> dockerd (socket unix)
docker compose                            containerd + runc
```

- Sem Docker Desktop e sem licença paga.  
- Nenhuma mudança na rede ou no firewall do Windows.  
- Nenhuma porta de administração do Docker exposta (o daemon não escuta em TCP).  
- O WSL, o SSH e o Docker sobem sozinhos quando você faz login.

## Pré-requisitos

- Windows 11 com virtualização habilitada na BIOS/UEFI.  
- `winget` disponível.  
- Permissão de administrador **somente** no passo 1 (instalar o WSL). Todo o resto roda em um PowerShell 7 comum.  
- PowerShell 7 instalado (`winget install --id Microsoft.PowerShell -e`). Todos os comandos abaixo foram feitos para ele.

Verifique a virtualização:

```powershell
(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled
```

&nbsp;

O resultado deve ser `True`.

---

## 1\. Instalar o WSL (sem distribuição)

Abra o PowerShell **como administrador**:

```powershell
wsl --install --no-distribution
```

&nbsp;

Reinicie o computador. Depois, em um PowerShell 7 normal:

```powershell
wsl --status
wsl --update
wsl --version
```

&nbsp;

O `wsl --status` deve mostrar `Versão Padrão: 2`. A mensagem dizendo que o WSL1 não é compatível é esperada e pode ser ignorada.

## 2\. Limitar memória e CPU do WSL

```powershell
$cfg = "$HOME\.wslconfig"
if (Test-Path $cfg) { Copy-Item $cfg "$cfg.bak" }
Set-Content $cfg -Encoding ascii -Value @"
[wsl2]
memory=4GB
processors=2
swap=1GB

[experimental]
autoMemoryReclaim=gradual
"@
Get-Content $cfg
```

&nbsp;

Ajuste `memory` conforme a RAM da máquina:

| RAM do notebook | `memory` sugerido |
| :---- | :---- |
| 8 GB | 2GB |
| 16 GB | 4GB |
| 32 GB ou mais | 6GB a 8GB |

O `autoMemoryReclaim=gradual` devolve ao Windows a memória ociosa.

## 3\. Importar o Alpine (versão estável atual, com checksum)

```powershell
$base = "https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/x86_64"
$yaml = curl.exe -fsSL "$base/latest-releases.yaml" | Out-String
$file = [regex]::Match($yaml, 'alpine-minirootfs-[\d\.]+-x86_64\.tar\.gz').Value
if (-not $file) { throw "Não achei o minirootfs" }

New-Item -ItemType Directory -Force C:\WSL\Alpine | Out-Null
$tar = "C:\WSL\Alpine\$file"
curl.exe -fsSL -o $tar "$base/$file"

$expected = ((curl.exe -fsSL "$base/$file.sha256") -split '\s+')[0]
$actual = (Get-FileHash $tar -Algorithm SHA256).Hash.ToLower()
if ($actual -ne $expected) { throw "Checksum não confere" }

wsl --import Alpine C:\WSL\Alpine $tar --version 2
Remove-Item $tar
```

&nbsp;

Confirme:

```powershell
wsl -l -v
```

&nbsp;

Deve aparecer `Alpine` com `VERSION 2`.

Se o download pelo script for bloqueado, baixe o arquivo `alpine-minirootfs-...-x86_64.tar.gz` pelo navegador em alpinelinux.org/downloads e use apenas a linha `wsl --import`.

## 4\. Criar a chave SSH no Windows

A chave só serve para abrir o SSH local do Alpine. Se o `ssh-keygen` pedir passphrase, aperte Enter duas vezes.

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh" | Out-Null
if (-not (Test-Path "$HOME\.ssh\id_ed25519_docker")) {
    ssh-keygen -t ed25519 -N "" -C "docker-alpine" -f "$HOME\.ssh\id_ed25519_docker"
}
```

&nbsp;

Crie o atalho de conexão `alpine-docker` (execute **uma única vez**, para não duplicar o bloco):

```powershell
Add-Content "$HOME\.ssh\config" @"

Host alpine-docker
    HostName 127.0.0.1
    Port 2222
    User root
    IdentityFile ~/.ssh/id_ed25519_docker
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new
"@
```

&nbsp;

## 5\. Configurar o Alpine: Docker, SSH e início automático

Este bloco instala os pacotes, configura o daemon, o servidor SSH (só em `127.0.0.1:2222`, só por chave) e o início automático de ambos quando a distro é ligada.

```powershell
$pub = (Get-Content "$HOME\.ssh\id_ed25519_docker.pub" -Raw).Trim()

$script = @'
set -e
apk update
apk add --no-cache docker docker-cli-compose iptables ip6tables nftables runc openssh

# Caminho do docker-proxy
P=$(command -v docker-proxy || true)
if [ -z "$P" ]; then
  P=$(apk info -L docker | grep -E '(^|/)docker-proxy$' | head -n1)
  [ -n "$P" ] && P="/$P"
fi
[ -n "$P" ] || { echo "docker-proxy nao encontrado"; exit 1; }

# Daemon do Docker (somente socket interno, sem TCP)
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<EOF
{"userland-proxy-path":"$P"}
EOF

# SSH: chave autorizada e servidor restrito ao loopback
ssh-keygen -A
mkdir -p /root/.ssh
chmod 700 /root/.ssh
echo "__PUBKEY__" > /root/.ssh/authorized_keys
chmod 600 /root/.ssh/authorized_keys

sed -i '/^# docker-ssh begin/,/^# docker-ssh end/d' /etc/ssh/sshd_config
cat >> /etc/ssh/sshd_config <<'EOF'
# docker-ssh begin
ListenAddress 127.0.0.1
Port 2222
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers root
# docker-ssh end
EOF
/usr/sbin/sshd -t

# Início automático de sshd e dockerd quando a distro liga
cat > /etc/wsl.conf <<'EOF'
[boot]
command = "sh -c 'export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin; pgrep sshd >/dev/null || /usr/sbin/sshd; pgrep dockerd >/dev/null || dockerd >/var/log/dockerd.log 2>&1 &'"
EOF

echo CONFIG_OK
'@.Replace('__PUBKEY__', $pub) -replace "`r`n","`n"

$b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($script))
wsl -d Alpine -u root sh -c "echo $b64 | base64 -d | sh"
```

&nbsp;

Ao final deve aparecer `CONFIG_OK`.

## 6\. Manter o WSL ativo no logon (tarefa agendada, sem administrador)

O WSL desliga a distro quando não há nenhum processo ligado a ela. Esta tarefa abre, sem janela, um processo que a mantém ativa a partir do login.

```powershell
wsl --terminate Alpine

Unregister-ScheduledTask -TaskName "StartDockerAlpine" -Confirm:$false -ErrorAction SilentlyContinue

$action  = New-ScheduledTaskAction -Execute "conhost.exe" -Argument "--headless wsl.exe -d Alpine -u root -- sleep infinity"
$trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
$principal = New-ScheduledTaskPrincipal -UserId $env:USERNAME -LogonType Interactive -RunLevel Limited
$settings  = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit (New-TimeSpan -Seconds 0)
Register-ScheduledTask -TaskName "StartDockerAlpine" -Action $action -Trigger $trigger -Principal $principal -Settings $settings -Force
Start-ScheduledTask -TaskName "StartDockerAlpine"

Start-Sleep 10
wsl -d Alpine -u root sh -c "pgrep dockerd >/dev/null && pgrep sshd >/dev/null && echo SERVICOS_OK"
```

&nbsp;

Deve aparecer `SERVICOS_OK`. Confira também que só o SSH escuta em portas locais do Alpine:

```powershell
wsl -d Alpine -u root sh -c "netstat -tln | grep -E '2375|2222'"
```

&nbsp;

O resultado deve mostrar apenas `127.0.0.1:2222`.

## 7\. Instalar o Docker CLI, o Compose e o Buildx no Windows

```powershell
winget install --id Docker.DockerCLI -e
winget install --id Docker.DockerCompose -e
winget install --id Docker.Buildx -e
```

&nbsp;

O ID do CLI é escrito com `CLI` em maiúsculas. O pacote do Compose já coloca o plugin na pasta de plugins do Docker (`~\.docker\cli-plugins`). O do Buildx não, então copie o executável para lá:

```powershell
$src = (Get-Command docker-buildx -ErrorAction SilentlyContinue).Source
if (-not $src) {
    $src = Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Recurse -Filter "docker-buildx*.exe" -ErrorAction SilentlyContinue |
           Select-Object -First 1 -ExpandProperty FullName
}
"Encontrado em: $src"

if ($src) {
    New-Item -ItemType Directory -Force "$HOME\.docker\cli-plugins" | Out-Null
    Copy-Item $src "$HOME\.docker\cli-plugins\docker-buildx.exe" -Force
}
```

&nbsp;

Sem o Buildx, o `docker compose up` constrói imagens com o builder clássico e exibe um aviso. Com ele, ficam disponíveis os recursos do BuildKit (multi-arquitetura, secrets, ssh, cache avançado).

Feche **todas as janelas** do Windows Terminal e abra uma nova, para o PATH atualizar. Depois confira:

```powershell
docker --version
docker compose version
docker buildx version
```

&nbsp;

## 8\. Criar o contexto Docker via SSH

A variável `DOCKER_HOST`, se existir, tem prioridade sobre o contexto, então remova-a:

```powershell
[Environment]::SetEnvironmentVariable("DOCKER_HOST", $null, "User")
Remove-Item Env:DOCKER_HOST -ErrorAction SilentlyContinue

docker context create alpine --docker "host=ssh://alpine-docker"
docker context use alpine
docker context ls
```

&nbsp;

O contexto `alpine` deve aparecer com `*` (ativo).

## 9\. Testar

```powershell
docker version
docker run --rm hello-world
docker run --rm alpine echo oi
docker run --rm -it alpine sh -c "echo interativo-ok"

docker run -d --rm --name t1 alpine sleep 60
docker exec t1 echo dentro-do-container
docker stop t1
```

&nbsp;

Teste de porta publicada (o resultado deve ser `200`):

```powershell
docker run --rm -d --name teste-web -p 127.0.0.1:8080:80 nginx
Start-Sleep 5
curl.exe -s -o NUL -w "%{http_code}`n" http://127.0.0.1:8080
docker stop teste-web
```

&nbsp;

Por fim, **reinicie o computador**, faça login e, sem abrir mais nada, rode `docker run --rm alpine echo oi`. Se imprimir `oi`, o WSL, o SSH e o Docker estão subindo sozinhos.

---

## Uso diário

### Bind mounts (pastas do Windows dentro dos contêineres)

O `docker compose` roda no Windows e resolve `./pasta` como `C:\dev\...`, mas o daemon é Linux e só enxerga o disco do Windows como `/mnt/c/...`. Por isso, nos **volumes do tipo bind mount**, o caminho precisa estar no formato `/mnt/c/...`. Por exemplo, `C:\dev\work\meu-projeto\backend` vira `/mnt/c/dev/work/meu-projeto/backend`. O `build` e o `COPY` do Dockerfile não são afetados, só os volumes.

**1\. Confirme que o Alpine enxerga o disco do Windows:**

```powershell
wsl -d Alpine -u root ls /mnt/c/Users
docker run --rm -v /mnt/c/Users:/x alpine ls /x
```

&nbsp;

Os dois comandos devem listar as pastas de usuário do Windows.

**2\. Deixe o `docker-compose.yml` portátil com uma variável** (assim ele continua funcionando para quem usa Docker Desktop):

```yaml
services:
  backend:
    volumes:
      - ${PROJECT_DIR:-.}/backend:/app
```

&nbsp;

Na sua máquina, crie um arquivo `.env` ao lado do `docker-compose.yml` (e coloque-o no `.gitignore`) com o caminho do projeto no formato do Linux:

```
PROJECT_DIR=/mnt/c/dev/work/meu-projeto
```

Quem não define `PROJECT_DIR` continua usando `.`, como antes. Na sua máquina, o volume passa a ser `/mnt/c/dev/work/meu-projeto/backend:/app`.

Se preferir não criar um `.env` em cada projeto, defina a variável uma vez no seu usuário (feche e abra o terminal depois):

```powershell
[Environment]::SetEnvironmentVariable("PROJECT_DIR", "/mnt/c/dev/work/meu-projeto", "User")
```

&nbsp;

Se fixar um caminho absoluto direto no `docker-compose.yml`, use também o formato `/mnt/c/...`, mas o arquivo deixa de funcionar em outras máquinas.

**Bancos de dados.** Use sempre volumes nomeados, que ficam no disco nativo do Linux e são muito mais rápidos:

```yaml
services:
  db:
    image: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
volumes:
  postgres_data:
```

&nbsp;

**Portas.** Publique em loopback, para não expor serviços na rede:

```yaml
ports:
  - "127.0.0.1:8080:80"
```

&nbsp;

Na linha de comando: `-p 127.0.0.1:8080:80`.

**Liberar memória** (desliga o WSL e todos os contêineres):

```powershell
wsl --shutdown
```

&nbsp;

**Religar sem reiniciar o computador:**

```powershell
Start-ScheduledTask -TaskName "StartDockerAlpine"
```

&nbsp;

Espere uns 10 segundos antes de usar o Docker.

**Limpeza** (remove contêineres parados, redes e imagens sem uso):

```powershell
docker system prune
```

&nbsp;

## Manutenção

**Atualizar o Docker do Alpine** (depois, reinicie a distro):

```powershell
wsl -d Alpine -u root sh -c "apk update && apk upgrade"
wsl --terminate Alpine
Start-ScheduledTask -TaskName "StartDockerAlpine"
```

&nbsp;

**Atualizar o CLI, o Compose e o Buildx no Windows:**

```powershell
winget upgrade --id Docker.DockerCLI
winget upgrade --id Docker.DockerCompose
winget upgrade --id Docker.Buildx
```

&nbsp;

O `winget upgrade` não atualiza a cópia do Buildx que está em `~\.docker\cli-plugins`. Depois de atualizá-lo, copie o executável novo de novo:

```powershell
$src = Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Recurse -Filter "docker-buildx*.exe" -ErrorAction SilentlyContinue |
       Select-Object -First 1 -ExpandProperty FullName
Copy-Item $src "$HOME\.docker\cli-plugins\docker-buildx.exe" -Force
docker buildx version
```

&nbsp;

**Diagnóstico rápido** (quando o `docker` não responder):

```powershell
wsl -l -v
Get-ScheduledTask -TaskName "StartDockerAlpine" | Select-Object TaskName, State
wsl -d Alpine -u root sh -c "pgrep -a sshd; pgrep -a dockerd; tail -n 20 /var/log/dockerd.log"
docker context ls
```

&nbsp;

- A distro `Alpine` deve estar `Running`.  
- A tarefa deve estar `Running`. Se não estiver, rode `Start-ScheduledTask -TaskName "StartDockerAlpine"`.  
- O contexto ativo deve ser `alpine`.

## Remover tudo

Isto apaga a distro Alpine **e todas as imagens, contêineres e volumes do Docker**.

```powershell
Unregister-ScheduledTask -TaskName "StartDockerAlpine" -Confirm:$false
docker context use default
docker context rm alpine
wsl --unregister Alpine
Remove-Item -Recurse -Force C:\WSL\Alpine
winget uninstall --id Docker.DockerCLI
winget uninstall --id Docker.DockerCompose
winget uninstall --id Docker.Buildx
Remove-Item "$HOME\.docker\cli-plugins\docker-buildx.exe" -ErrorAction SilentlyContinue
```

&nbsp;

Remova também o bloco `Host alpine-docker` de `~\.ssh\config` e os arquivos `~\.ssh\id_ed25519_docker*`.

## Referência rápida dos arquivos

| Onde | Arquivo | Função |
| :---- | :---- | :---- |
| Windows | `~\.wslconfig` | Limites de memória, CPU e swap do WSL |
| Windows | `~\.ssh\config` | Atalho `alpine-docker` para o SSH |
| Windows | `~\.ssh\id_ed25519_docker` | Chave privada para entrar no Alpine |
| Windows | `~\.docker\cli-plugins\` | Plugins do Docker CLI (`docker-compose.exe` e `docker-buildx.exe`) |
| Alpine | `/etc/docker/daemon.json` | Configuração do daemon do Docker |
| Alpine | `/etc/wsl.conf` | Inicia o SSH e o Docker quando a distro liga |
| Alpine | `/etc/ssh/sshd_config` | SSH restrito a `127.0.0.1:2222`, só por chave |
| Alpine | `/var/log/dockerd.log` | Log do daemon |

&nbsp;