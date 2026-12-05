# Java portátil no Windows (sem instalador)

Este tutorial configura o Java a partir do ZIP, sem instalador e sem administrador. Cada versão fica numa pasta em `C:\jdks`. A pasta `C:\jdks\current` aponta para a versão padrão, e comandos do PowerShell trocam essa versão.

```
C:\jdks\
├── jdk-21\
├── jdk-25\
└── current  →  jdk-21   (atalho para a versão padrão)
```

Todos os comandos rodam no **PowerShell 7 (`pwsh`)**, sem abrir como administrador.

---

## 1\. Liberar o PowerShell no Acesso a pastas controladas

Se o **Acesso a pastas controladas** do Windows estiver ativo, ele impede o PowerShell de gravar o perfil na pasta Documentos. Para liberar:

1. Abra **Segurança do Windows → Proteção contra vírus e ameaças → Gerenciar proteção contra ransomware** (tela **Proteção contra ransomware**).  
2. Se **Acesso a pastas controladas** estiver **Ativado**, clique em **Permitir um app por meio do Acesso a pastas controladas**.  
3. Clique em **Adicionar um aplicativo permitido → Procurar todos os aplicativos** e escolha: `C:\Program Files\PowerShell\7\pwsh.exe`

Se o Acesso a pastas controladas estiver desativado, pule esta etapa.

---

## 2\. Baixar e extrair o JDK

Defina a versão na primeira linha e rode o bloco:

```powershell
$v = 21
$ProgressPreference = "SilentlyContinue"
New-Item -ItemType Directory -Force C:\jdks | Out-Null
Invoke-WebRequest "https://api.adoptium.net/v3/binary/latest/$v/ga/windows/x64/jdk/hotspot/normal/eclipse" -OutFile "C:\jdks\jdk$v.zip"
Expand-Archive "C:\jdks\jdk$v.zip" -DestinationPath C:\jdks
Get-ChildItem C:\jdks -Directory | Where-Object { $_.Name -match "^jdk-$v[.+]" } | Rename-Item -NewName "jdk-$v"
Remove-Item "C:\jdks\jdk$v.zip"
Test-Path "C:\jdks\jdk-$v\bin\java.exe"    # deve retornar True
```

&nbsp;

- O JDK é o **Eclipse Temurin**, a versão GA mais recente da linha escolhida.  
- Em processador ARM (Snapdragon), troque `x64` por `aarch64` na URL.

---

## 3\. Criar a pasta `current` (versão padrão)

```powershell
New-Item -ItemType Junction -Path C:\jdks\current -Target C:\jdks\jdk-21
```

&nbsp;

Uma *junction* é um atalho de pasta e não exige administrador.

---

## 4\. Configurar `JAVA_HOME` e o `Path` do usuário

Estas são as variáveis da sua conta, não as do sistema. **Rode este bloco uma vez só**, porque rodar de novo duplica a entrada no `Path`.

```powershell
$k = [Microsoft.Win32.Registry]::CurrentUser.OpenSubKey("Environment", $true)
$p = $k.GetValue("Path", "", "DoNotExpandEnvironmentNames")
$k.SetValue("Path", "C:\jdks\current\bin;$p", "ExpandString")
$k.Close()
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\jdks\current", "User")
```

&nbsp;

As variáveis apontam sempre para `C:\jdks\current`. Para trocar de versão, basta mudar o atalho, sem mexer nelas de novo.

---

## 5\. Criar os comandos de troca no perfil do PowerShell

```powershell
New-Item -ItemType Directory -Force (Split-Path $PROFILE) | Out-Null
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned -Force
if (!(Test-Path $PROFILE)) { New-Item -Path $PROFILE -ItemType File -Force | Out-Null }
Add-Content $PROFILE @'

# Troca o Java padrao (vale para tudo, na hora)
function Set-DefaultJava($v) {
    if (!(Test-Path "C:\jdks\jdk-$v\bin\java.exe")) { Write-Host "JDK $v nao encontrado"; return }
    cmd /c rmdir C:\jdks\current
    New-Item -ItemType Junction -Path C:\jdks\current -Target "C:\jdks\jdk-$v" | Out-Null
    java -version
}

# Usa outra versao so neste terminal
function Use-Java($v) {
    if (!(Test-Path "C:\jdks\jdk-$v\bin\java.exe")) { Write-Host "JDK $v nao encontrado"; return }
    $env:JAVA_HOME = "C:\jdks\jdk-$v"
    $env:Path = "C:\jdks\jdk-$v\bin;" + (($env:Path -split ";" | Where-Object { $_ -notlike "C:\jdks\*" }) -join ";")
    java -version
}

# Lista os JDKs instalados
function List-Java { Get-ChildItem C:\jdks -Directory -Filter "jdk-*" | Select-Object -ExpandProperty Name }
'@
Select-String -Path $PROFILE -Pattern "List-Java"    # deve mostrar a linha da função
```

&nbsp;

---

## 6\. Testar

Feche o terminal, abra um novo e rode:

```powershell
java -version      # deve mostrar a versão 21
$env:JAVA_HOME     # C:\jdks\current
List-Java          # jdk-21
```

&nbsp;

---

## Uso no dia a dia

| Comando | O que faz |
| :---- | :---- |
| `List-Java` | Lista os JDKs instalados em `C:\jdks` |
| `Set-DefaultJava 25` | Muda a versão padrão para tudo (terminais, IDEs, programas), na hora |
| `Use-Java 25` | Usa outra versão só no terminal atual, sem mudar o padrão |

### Adicionar outra versão

Repita a **etapa 2** com outro número em `$v` (por exemplo, `$v = 25`) e, se quiser que ela seja o padrão, rode:

```powershell
Set-DefaultJava 25
```

&nbsp;

As etapas 3 a 5 não precisam ser repetidas.

### IDEs

- Para a IDE acompanhar o padrão, aponte o JDK para `C:\jdks\current`.  
- Para fixar uma versão num projeto, aponte para `C:\jdks\jdk-21`, `C:\jdks\jdk-25` etc.

---

## Remover tudo

```powershell
# Tira C:\jdks\current\bin do Path do usuário
$k = [Microsoft.Win32.Registry]::CurrentUser.OpenSubKey("Environment", $true)
$p = $k.GetValue("Path", "", "DoNotExpandEnvironmentNames")
$k.SetValue("Path", (($p -split ";" | Where-Object { $_ -and $_ -ne "C:\jdks\current\bin" }) -join ";"), "ExpandString")
$k.Close()
[Environment]::SetEnvironmentVariable("JAVA_HOME", $null, "User")

# Apaga o atalho e os JDKs
cmd /c rmdir C:\jdks\current
Remove-Item C:\jdks -Recurse -Force
```

&nbsp;

Por fim, abra o perfil com `notepad $PROFILE` e apague as funções `Set-DefaultJava`, `Use-Java` e `List-Java`.