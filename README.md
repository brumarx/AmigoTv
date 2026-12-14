# TV Atalhos (AmigoTv)

**Resolve o problema das boxes Android chinesas (X96Q, X96, MXQ, H96, T95, …) que não deixam adicionar certas apps ao ecrã inicial.**

**Também serve em Smart TVs com Android TV / Google TV (ex.: Xiaomi) para uma app, como a amigo tv, abrir sozinha quando se liga a TV.**

## O problema

Instala uma app como a **amigo tv** (Vodafone), Disney+ ou outra app feita para Android TV. A app instala bem, mas:

- não aparece no ecrã inicial da box;
- no botão **"+"** do ecrã inicial ela não aparece para adicionar;
- para a abrir tem de ir à Play Store → *As minhas apps* → *Abrir*.

**Porquê?** Estas apps só têm ícone de *Android TV* (`LEANBACK_LAUNCHER`). O ecrã inicial de fábrica destas boxes (ex.: `com.droidlogic.xlauncher`) só mostra apps com ícone de telemóvel (`LAUNCHER`). A app está lá, o ecrã inicial é que não a vê.

## A solução

A **TV Atalhos** é uma app pequena (~30 KB), sem anúncios, sem internet e sem recolha de dados, que:

| Função | O que faz |
|---|---|
| **Lista todas as apps** | Mostra também as apps só de TV. Carregue **OK** para abrir. |
| **Atalho 1 / 2 / 3** | Cria um ícone *"Atalho N"* que **aparece no "+" do ecrã inicial de fábrica**. Adicione-o ao ecrã inicial e ele abre diretamente a app escolhida. |
| **Abrir ao ligar a box** | A app escolhida (ex.: amigo tv) abre sozinha uns segundos depois de ligar a box. |
| **Só esta app (sempre aberta)** | Ideal para **pessoas idosas**: a TV fica sempre na app escolhida. Ao ligar, ao carregar em HOME ou ao sair da app, ela volta a abrir. **Saída escondida:** carregar **3 vezes seguidas em HOME** abre a TV Atalhos. |
| **Desligar a sério (sem standby)** | No modo *Só esta app*, o botão de desligar do comando **desliga mesmo a TV** em vez de a pôr em standby: a TV Atalhos escolhe sozinha *Desligar* no menu da TV. Assim a app nunca fica dias aberta até encravar, e ao ligar tudo arranca do zero. |
| **amigo tv direto no canal 1** | No arranque e no modo *Só esta app*, a amigo tv abre logo no **canal 1** em direto (em vez do menu). Depois muda-se de canal normalmente com o comando. |
| **Espera pela internet** | Se o Wi-Fi ainda não ligou, mostra **"A ligar à internet…"** em letras grandes e só abre a app quando houver internet (e volta a ligar o Wi-Fi se estiver desligado). |

## Aparelhos testados

| Aparelho | Sistema | Para que se usou | Resultado |
|---|---|---|---|
| Box **X96Q** (Allwinner H313, ecrã inicial `droidlogic.xlauncher`) | Android 10 | Pôr a amigo tv no ecrã inicial (Atalho 1) | ✅ |
| TV **Xiaomi MiTV** (MOOR2) | Google TV, Android 11 | amigo tv abrir sozinha ao ligar a TV | ✅ (testado desligando da tomada) |
| TV **Xiaomi MiTV** (MOOR2) | Google TV, Android 11 | Só esta app (amigo tv sempre aberta; 3× HOME para sair) | ✅ |
| TV **Xiaomi MiTV** (MOOR2) | Google TV, Android 11 | Botão de desligar desliga a sério; ao ligar, amigo tv abre após o Wi-Fi | ✅ |

Nas TVs com **Google TV / Android TV** o ecrã inicial já mostra as apps de TV, por isso o que interessa aí é a função **Abrir ao ligar**. Nas **boxes chinesas** interessam as duas.

Funcionou noutro aparelho? Abra uma *issue* com o modelo e a versão do Android para o juntarmos à lista.

## Instalação

1. Descarregue **`TvAtalhos.apk`** da página [Releases](../../releases) (ou da pasta do repositório).
2. Instale na box de uma destas formas:
   - por **pen USB**: copie o APK, abra com o *FileManager* da box e instale (aceite "fontes desconhecidas");
   - por **Downloader** / browser da box, com o link do APK;
   - por **ADB**: `adb connect IP_DA_BOX:5555` e depois `adb install TvAtalhos.apk`.
3. Se aparecer o aviso do *Play Protect*, escolha **"Instalar mesmo assim"**.
4. **Abra a TV Atalhos uma vez**, porque o Android não deixa uma app correr no arranque se nunca foi aberta.

### Instalação rápida pela rede (computador com ADB)

Faz tudo de uma vez: instala, dá a permissão de "Abrir ao ligar" e abre a app na TV.

1. Na TV: **Definições → Sobre → carregar 7 vezes em "Compilação"**. Depois, em **Opções de programador**, ligue a **Depuração USB** (nas Xiaomi/Google TV: *Definições → Sistema → Acerca → Compilação do SO Android TV*).
2. Veja o IP da TV em *Definições → Rede*.
3. No computador (Linux/Mac, com `adb` instalado):
   ```
   ./instalar-adb.sh 192.168.1.57
   ```
   Para o modo **Só esta app**, junte `--so-esta-app` (liga o serviço de acessibilidade necessário):
   ```
   ./instalar-adb.sh 192.168.1.57 --so-esta-app
   ```
4. Na primeira vez, aceite na TV o aviso **"Permitir depuração"** (marque *Permitir sempre*).
5. Na TV, escolha a app → **manter OK** (ou MENU) → **Abrir automaticamente ao ligar a box**.

## Como usar (com o comando)

1. Abra a **TV Atalhos** (aparece no "+" do ecrã inicial e na lista de apps).
2. Escolha a app (ex.: *amigo tv*) e **mantenha OK carregado** ou carregue no botão **MENU**.
3. Escolha:
   - **Abrir automaticamente ao ligar a box**; ou
   - **Pôr no Atalho 1** (ou 2, 3).
4. Para o modo **Só esta app**: a app pede para ligar o serviço **"TV Atalhos – só esta app"** em *Definições → Acessibilidade* (ou use `./instalar-adb.sh IP --so-esta-app`). A partir daí, a app fica sempre aberta. **Para sair: 3× HOME.** Para desligar: 3× HOME → escolha a app → *Desligar modo "só esta app"*.
5. Para o atalho: vá ao ecrã inicial da box → **"+"** → marque **"Atalho 1"**. Esse ícone passa a abrir a app escolhida.

O botão **Ajuda** dentro da app explica o mesmo no ecrã da TV.

### Permissão para "Abrir ao ligar"

A partir do Android 10, só se pode abrir uma app no arranque com a permissão **"Sobrepor a outras apps"**. A TV Atalhos abre esse ecrã automaticamente. Se a sua box não tiver esse ecrã, dê a permissão por ADB:

```
adb shell appops set pt.tvatalhos SYSTEM_ALERT_WINDOW allow
```

### Porque é que o "Só esta app" usa Acessibilidade?

As TVs com Google TV (ex.: Xiaomi) **não deixam trocar o ecrã inicial**. Por isso, a TV Atalhos usa um serviço de acessibilidade que só vê **qual app** está aberta, e não o conteúdo das apps. Quando aparece o ecrã inicial, volta a abrir a app escolhida. Ao carregar no botão de desligar, acende o ecrã por um instante ("A desligar…"), abre o menu de desligar da TV e carrega em **Desligar**. Não precisa de internet e não recolhe dados.

## Problemas comuns

- **O "Atalho N" não aparece no "+"**: reinicie a box. Alguns ecrãs iniciais só atualizam a lista depois de reiniciar.
- **A app só abre uns 10–20 segundos depois do ecrã inicial**: é normal. A TV Atalhos espera uns segundos para o ecrã inicial não ficar por cima, e a app escolhida ainda demora a carregar.
- **Ao carregar em desligar aparece "A desligar…" e o menu da TV**: é normal, dura 1–2 segundos e a TV desliga. Se o menu da sua TV não tiver o botão *Desligar* (ou *Power off*), a TV volta ao normal ao fim de 15 s.
- **A app não abre sozinha ao ligar**: confirme a permissão acima e que abriu a TV Atalhos pelo menos uma vez. Teste **desligando da tomada**, porque o botão de desligar do comando só põe a TV em espera e não é um arranque completo. Algumas boxes têm um "gestor de arranque"/"limpeza de memória" que bloqueia apps. Nesse caso, ponha a TV Atalhos como permitida.
- **Os ícones dos atalhos dizem "Atalho 1/2/3" e não o nome da app**: é uma limitação do Android, porque o nome do ícone é fixo dentro do APK. A lista de cima na TV Atalhos mostra a que app corresponde cada atalho.

- **A amigo tv às vezes pede o email e a palavra-passe** (perdeu a sessão): desde a v1.6 a TV Atalhos pode **entrar sozinha**. Quando aparece o ecrã de login da amigo tv, preenche o email e a senha e carrega em *Avançar*.
  - **Como ativar**: no computador, preencha `AMIGO_EMAIL`, `AMIGO_PASSWORD` e `TV_IP` num ficheiro `.env` (fora do repositório, nunca o publique) e corra `./login-amigo-adb.sh caminho/do/.env`. Para apagar: `./login-amigo-adb.sh --apagar caminho/do/.env`.
  - Os dados ficam **só na TV**, na memória privada da TV Atalhos. Só o ADB os pode gravar; outras apps da TV não.
  - Precisa do serviço de acessibilidade **"TV Atalhos – só esta app"** ligado (é o que vê o ecrã de login; `./instalar-adb.sh IP --so-esta-app` liga-o).
  - Faz no máximo **2 tentativas a cada 10 minutos**, para não bloquear a conta se a senha estiver errada. Se mudar a senha da conta, volte a correr o script.
  - Se continuar a perder a sessão, evite "limpezas de memória/dados" automáticas (ex.: *Gestor da TV* da Xiaomi, *MemoryClean* das boxes) e confirme na Vodafone o limite de aparelhos da conta.
- **A amigo tv pede um PIN ao abrir certos canais/programas**: é o **controlo parental**, que a TV Atalhos não preenche. Desligue-o nas definições da própria app (*Definições → Controlo parental / Programas bloqueados*).

## Levar a box em viagem (WireGuard sempre ligado a casa)

Uma box pode ficar com a VPN **WireGuard sempre ligada** ao router de casa. Fora de casa, tudo passa por casa e a amigo tv, o Plex, etc. funcionam como se estivesse na rede local. Testado numa **X96Q** (Android 10).

- **Instalar o WireGuard**: na TV Atalhos → **Manutenção** (está no catálogo, com o certificado oficial verificado), ou por ADB com o APK de `download.wireguard.com/android-client/`.
- **A TV Atalhos não fecha o WireGuard**: ao abrir uma app pela TV Atalhos, as outras apps em segundo plano são fechadas para libertar memória, mas o WireGuard fica sempre de fora.
- **DNS**: no `.conf` use `DNS = 8.8.8.8, 8.8.4.4`. Com `1.1.1.1` (Cloudflare) a amigo tv dá o erro **TAV1830**, porque não encontra a cache da operadora.
- **Sempre ligada**: ligue o túnel uma vez na app e deixe-o ligado. Depois, por ADB:
  ```
  adb shell appops set com.wireguard.android ACTIVATE_VPN allow
  adb shell settings put secure always_on_vpn_app com.wireguard.android
  adb shell settings put secure always_on_vpn_lockdown 0
  ```
  Ao ligar a box, o WireGuard volta a ligar os túneis que estavam ligados quando ela foi desligada. Se desligar o túnel à mão, ele fica desligado. Com `lockdown 0`, se a VPN falhar (ex.: hotel que bloqueia VPN), a box continua com internet normal.

O passo a passo completo (criar a chave, importar o túnel sem mexer no comando) está no README do [wg-manager](https://github.com/brumarx/wg-manager#box-android-tv-sempre-ligada-a-casa-viagens).

## Compilar (programadores)

Não precisa de Android Studio nem de Gradle. Em Debian/Ubuntu (incluindo Raspberry Pi):

```
sudo apt install aapt apksigner dalvik-exchange android-sdk-platform-23 openjdk-17-jdk-headless zipalign python3-pil
./build.sh
```

Gera `TvAtalhos.apk`. Na primeira vez cria a chave de assinatura `release.jks`. Guarde-a (não vai para o git), porque as atualizações têm de ser assinadas com a mesma chave.

Estrutura:

- `AndroidManifest.xml`: atividade principal, 3 *activity-alias* de atalho (desativados até serem usados) e o recetor de arranque.
- `src/pt/tvatalhos/`: `MainActivity` (lista e opções), `SlotActivity` (abre a app de um atalho), `BootReceiver` (abre a app no arranque), `GuardService` (modo "só esta app"), `Apps` (utilitários e configuração).
- `tools/icons.py`: gera os ícones.
- `instalar-adb.sh`: instala na TV pela rede e dá a permissão de arranque.

## Licença

MIT
