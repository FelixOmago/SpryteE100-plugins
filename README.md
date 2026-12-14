# Spryte & E100 plugins for SnowRunner (PC)

[English](#english) | [Português](#português)

**Download:** [latest release](https://github.com/FelixOmago/SpryteE100-plugins/releases/latest)

## English

These plugins are required by the **[Spryte & E100 - Real Tracked Vehicles Pack](https://mod.io/g/snowrunner/m/spryte-e100-real-tracked-vehicles-pack)** mod on mod.io (Thiokol Spryte and Panzerkampfwagen E100). Without them the vehicles cannot turn.

| Plugin | What it does |
|---|---|
| `Ural06.dll` | Tank steering (including turning on the spot), animated tracks and road wheels, E100 crane hook and reach |
| `flutua_spryte.dll` | Flotation: both vehicles sink much less in mud and snow |

### Requirements
- SnowRunner for PC (Steam), build 26218478. After a game update the plugins switch themselves off until a new version is released.
- The [vehicle mod from mod.io](https://mod.io/g/snowrunner/m/spryte-e100-real-tracked-vehicles-pack).

### Install
1. Close the game.
2. Download the zip from the [latest release](https://github.com/FelixOmago/SpryteE100-plugins/releases/latest).
3. Copy the `Sources` folder from the zip into the SnowRunner folder (for example `C:\Program Files (x86)\Steam\steamapps\common\SnowRunner`) and accept the merge.
4. Start the game. The plugins load by themselves. F9 turns Ural06 on and off.

### Optional: Script Manager (easier install)
![SnowRunner Script Manager window with the two plugins turned on](docs/script-manager-en.png)

**SnowRunner Script Manager** is a small program that can make installing easier: no copying folders by hand. It installs SnowLoader, accepts scripts by drag and drop, and gives each one an on/off switch. It works in English and Portuguese.

1. Close the game. Download `SnowRunnerScriptManager-0.4.zip` and `SpryteE100-plugins-1.0.zip` from the [latest release](https://github.com/FelixOmago/SpryteE100-plugins/releases/latest).
2. Extract the manager anywhere and open `SnowRunnerScriptManager.exe`. It looks for the game by itself; if it is not found, choose `SnowRunner.exe` in `Sources\Bin`.
3. If you see an **Install SnowLoader** or **Install** button, click it (needs internet).
4. Drag `SpryteE100-plugins-1.0.zip` into the window, without extracting it.
5. Click **Play**.

Windows may show a warning because the program has no digital signature. Only use the copy downloaded from this page.

### Good to know
- The first time, drive an undamaged Spryte for a few seconds so the plugin can learn the track shape.
- Flotation can be adjusted in `Sources\Bin\SnowLoader\flutua_spryte.ini`.
- Online, players without the plugins see static tracks.
- Antivirus software may flag the plugins because they inject code into the game.

### Uninstall
Delete `Ural06.dll` and `flutua_spryte.dll` from `Sources\Bin\SnowLoader\scripts`. If you use no other scripts, also delete `dinput8.dll` and `SnowLoader.asi` from `Sources\Bin`.

## Português

Estes plugins são obrigatórios para o mod **[Spryte & E100 - Real Tracked Vehicles Pack](https://mod.io/g/snowrunner/m/spryte-e100-real-tracked-vehicles-pack)**, disponível no mod.io (Thiokol Spryte e Panzerkampfwagen E100). Sem eles, os veículos não fazem curva.

| Plugin | O que faz |
|---|---|
| `Ural06.dll` | Direção de tanque (inclusive giro no lugar), esteiras e rodas animadas, gancho e alcance do guindaste do E100 |
| `flutua_spryte.dll` | Flutuação: os dois afundam bem menos na lama e na neve |

### Requisitos
- SnowRunner para PC (Steam), build 26218478. Depois de uma atualização do jogo, os plugins se desligam sozinhos até sair uma versão nova.
- O [mod dos veículos, no mod.io](https://mod.io/g/snowrunner/m/spryte-e100-real-tracked-vehicles-pack).

### Instalação
1. Feche o jogo.
2. Baixe o zip na [última versão](https://github.com/FelixOmago/SpryteE100-plugins/releases/latest).
3. Copie a pasta `Sources` do zip para a pasta do SnowRunner (por exemplo `C:\Program Files (x86)\Steam\steamapps\common\SnowRunner`) e aceite mesclar.
4. Abra o jogo. Os plugins ligam sozinhos. F9 liga e desliga o Ural06.

### Opcional: Script Manager (instalação mais fácil)
![Janela do SnowRunner Script Manager com os dois plugins ligados](docs/script-manager-pt.png)

O **SnowRunner Script Manager** é um programa pequeno que pode facilitar a instalação: você não precisa copiar pastas na mão. Ele instala o SnowLoader, aceita scripts arrastados para a janela e tem uma chave para ligar e desligar cada um. Funciona em português e inglês.

1. Feche o jogo. Baixe o `SnowRunnerScriptManager-0.4.zip` e o `SpryteE100-plugins-1.0.zip` na [última versão](https://github.com/FelixOmago/SpryteE100-plugins/releases/latest).
2. Extraia o manager em qualquer pasta e abra o `SnowRunnerScriptManager.exe`. Ele procura o jogo sozinho; se não achar, escolha o `SnowRunner.exe` em `Sources\Bin`.
3. Se aparecer o botão **Instalar SnowLoader** ou **Instalar**, clique nele (precisa de internet).
4. Arraste o `SpryteE100-plugins-1.0.zip` para a janela, sem extrair.
5. Clique em **Jogar**.

O Windows pode mostrar um aviso, porque o programa não tem assinatura digital. Use só a cópia baixada desta página.

### Bom saber
- Na primeira vez, dirija um Spryte sem dano por alguns segundos para o plugin aprender o formato da esteira.
- A flutuação pode ser ajustada em `Sources\Bin\SnowLoader\flutua_spryte.ini`.
- No online, quem não tem os plugins vê as esteiras paradas.
- O antivírus pode reclamar, porque os plugins injetam código no jogo.

### Desinstalar
Apague `Ural06.dll` e `flutua_spryte.dll` de `Sources\Bin\SnowLoader\scripts`. Se não usar outros scripts, apague também `dinput8.dll` e `SnowLoader.asi` de `Sources\Bin`.

## Credits / Créditos
- Plugins and Script Manager: Jason
- [SnowLoader](https://github.com/maxpowa/SnowLoader) by maxpowa
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG
- [Frida](https://frida.re), Dear ImGui and MinHook

See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Provided as is, without warranty. Not affiliated with the makers of SnowRunner.