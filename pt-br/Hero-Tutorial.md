# Tutorial de heróis: Java e Bedrock

**Idioma:** [English](../Hero-Tutorial.md) · [Türkçe](../tr/Hero-Tutorial.md) · [Español](../es/Hero-Tutorial.md) · **Português (BR)** · [Deutsch](../de/Hero-Tutorial.md) · [Русский](../ru/Hero-Tutorial.md) · [简体中文](../zh-cn/Hero-Tutorial.md)

[Voltar ao início](../README.md) (o resto da wiki está em inglês)

Esta página leva você de uma instalação nova até jogar com o seu próprio herói. A parte 1 é o Minecraft **Java Edition** (Fabric, NeoForge ou Forge; Minecraft 26.3, 26.4, 1.21.1 ou 1.20.1), onde você cria heróis dentro do jogo só com o mouse. A parte 2 é o Minecraft **Bedrock Edition**, onde você joga com heróis pelo add-on.

No jogo, os menus do Studio estão em inglês; este guia usa os mesmos nomes em **negrito**.

| | Java Edition (mod 2.1.1) | Bedrock Edition (add-on 1.1.1) |
|---|---|---|
| Criar um herói novo no jogo | Sim: MVHC Studio (F8) | Não: crie um heropack de Bedrock como arquivos (parte 2, passo 6) |
| Jogar com heróis | Sim | Sim: os seis heróis de exemplo |
| Poderes, HUD, árvore de habilidades | Sim | Sim |

> **O add-on de Bedrock ainda é uma versão inicial.** Espere bugs e detalhes sem acabamento, e por favor relate cada problema na página do CurseForge.

---

## Parte 1: Java Edition

### 1. Instalação

1. Instale o **Minecraft 26.3 ou 26.4** (Fabric Loader 0.20.1+ com Fabric API, ou NeoForge; Java 25), **1.21.1** (Fabric com Fabric API, NeoForge ou Forge; Java 21) ou **1.20.1** (Fabric com Fabric API, ou Forge; Java 17).
2. Coloque o jar do Multiverse Heroes Core (e a Fabric API no Fabric) em `.minecraft/mods/`.
3. Inicie o jogo e abra um **mundo singleplayer**.

O mod não vem com heróis: quem cria é você. O resto desta parte mostra como.

### 2. Abra o modo simples

Aperte **F8**. O Studio abre em **Meu herói** (My Hero, modo simples): seis cartões que ficam **Pronto** (Ready) quando estão prontos. A prévia 3D à direita mostra o herói enquanto você o altera. Aqui você não precisa escrever JSON nem mexer em nós. Desde a 2.1.1 o modo simples está em português; entre parênteses fica o nome em inglês das versões anteriores.

![Modo simples: seis cartões e prévia 3D ao vivo](../images/tutorial/java_simple_mode.jpg)

### 3. Cartão 1: Nome e cor (Name & Color)

Digite o nome do herói e escolha a cor principal.

### 4. Cartão 2: Aparência (Appearance)

Escolha uma de três aparências:

- **Sua própria skin:** o herói usa a sua skin do Minecraft.
- **Importar um PNG:** um arquivo de skin 64×64.
- **Pintar uma:** abre o editor de pixels. **Mirror** pinta os dois lados de uma vez, **Guide** mostra qual parte da textura é cada parte do corpo, e as duas camadas (base e superior) servem para adicionar uma jaqueta ou uma máscara.

![Editor de pixels com espelho, guia, camadas e prévia 3D](../images/tutorial/java_pixel_editor.jpg)

### 5. Cartão 3: Traje e itens (Suit & Items)

Adicione peças do traje: capacete, peitoral, calças e botas. **Vestir o traje é o que transforma o jogador no seu herói**, então adicione pelo menos uma peça. Cada peça tem o seu próprio ícone, que você também pode pintar.

### 6. Cartão 4: Poderes (Powers)

Escolha os cartões de poder prontos que quiser. Para criar um novo, abra **Power Recipe** e escolha quatro cartões:

1. **Comes from (origem):** mão, item na mão, chão ou olhos.
2. **Shape (forma):** raio, anel ao seu redor, projétil, cone ou explosão à frente.
3. **Motion (movimento):** instantâneo, viaja, teleguiado ou órbita.
4. **Effect (efeito):** dano, repulsão, atordoar, fogo ou curar você.

Clique em um cartão para mudá-lo (clique direito volta). Depois ajuste cor, dano, recarga e alcance, e aperte **Apply recipe**.

![Power Recipe: quatro cartões formam um poder jogável](../images/tutorial/java_power_recipe.jpg)

### 7. Cartão 5: Aba criativa (Creative Tab)

Escolha em qual aba criativa o seu traje e os seus itens aparecem. Arraste os itens na ordem que quiser. Você pode adicionar mais abas e dar a cada uma um nome e um ícone.

![Editor de abas criativas](../images/tutorial/java_creative_tabs.jpg)

### 8. Cartão 6: Testar (Try It)

O último cartão verifica se está tudo pronto. Aperte **Salvar e vestir** (Save & Wear Suit): o pack é salvo em `.minecraft/mvhc/<seu pack>/`, carregado no mundo na hora e o traje é vestido em você. **Só salvar** (Save Only) salva sem vestir.

### 9. Jogue com o seu herói

O painel do herói aparece no canto superior esquerdo com vida, energia, os seus cartões de poder e as teclas, e as barras próprias do herói.

![Painel HUD do herói](../images/tutorial/java_hud.jpg)

| Tecla | Ação |
|---|---|
| **R F C X V** | Poderes 1 a 5 |
| **B** | Lista de poderes: qual poder fica em cada tecla |
| **[** | Trocar o conjunto de poderes |
| **]** | Árvore de habilidades |
| **\\** | Seleção de herói |
| **F7** | Designer de HUD |
| **F8** | MVHC Studio |
| **F9** | Modo foto |

Todas as teclas podem ser mudadas em Opções → Controles. Heróis sem traje também podem ser escolhidos na **seleção de herói** (`\`).

![Seleção de herói](../images/tutorial/java_hero_select.jpg)

### 10. Indo além

- **Hero Wizard** (F8 → **Wizard**): comece com um de seis arquétipos (energia voadora, velocidade, tanque, lutador, elementalista, tecnologia) e tenha um herói jogável em poucos cliques.

  ![Hero Wizard](../images/tutorial/java_wizard.jpg)

- **Modo especialista** (botão **Especialista**, Expert): cada poder é um grafo de nós. Ligue *Key pressed* → *Punch* → *Particles* → *Play sound* e você tem um movimento. Veja [MVHC Studio](../MVHC-Studio.md) e [Node Reference](../Node-Reference.md).

  ![Editor de nós](../images/tutorial/java_node_editor.jpg)

- **À mão:** um heropack é uma pasta de arquivos JSON. [Your First Hero](../Your-First-Hero.md) cria o mesmo herói num editor de texto.
- **Compartilhe:** o seu pack é uma pasta normal em `.minecraft/mvhc/`. Compacte-a ou exporte um `.mvhcpack` selado (veja [Sharing and Pack Protection](../Sharing-and-Protection.md)).
- **Algo deu errado?** Rode `/mvhc issues`: ele mostra o arquivo e o motivo. Depois de editar arquivos à mão, use F8 → **Reload** (ou **Ctrl+R**, ou `/mvhc reload`).

---

## Parte 2: Bedrock Edition

### 1. Instale o add-on

1. Baixe **MultiverseHeroesCore-Bedrock-1.1.1.mcaddon** na aba **Files** do CurseForge. Você precisa do Minecraft Bedrock **1.26.60 ou mais novo**.
2. Abra o arquivo. O Minecraft inicia e importa o pacote de comportamento e o de recursos.
3. Crie um mundo (ou edite um), abra **Pacotes de comportamento** e ative **Multiverse Heroes Core**. O pacote de recursos vem junto.
4. Ative os comandos (cheats) se quiser usar `/give` ou os comandos de operador. O modo criativo é o jeito mais fácil de pegar os trajes.

Ao entrar, uma tela **Controls** explica os controles (mais no passo 4).

### 2. Pegue um traje

O add-on de Bedrock vem com seis heróis: **Aegis Drone, Astral Weaver, Solar Sentinel, Storm Monk, Titan Vanguard** e **Volt Strider**. No inventário criativo, pesquise o nome do herói para achar as peças do traje.

![Pesquisa no inventário criativo: o traje do Storm Monk](../images/tutorial/bedrock_inventory.jpg)

### 3. Vire o herói

Vista as peças do traje que o herói precisa, ou deixe o menu fazer isso:

1. Rode **`/mvhc:menu`**. A tela **Hero Equipment** lista todos os heróis.
2. Clique em um herói. À direita aparecem os atributos e quais peças você tem (por exemplo *Equipped: 0 / 4 required*).
3. Aperte **Wear from inventory**. Com todas as peças vestidas, o herói aparece como **Current hero**.

![Hero Equipment: escolha um herói](../images/tutorial/bedrock_menu.jpg)

![As quatro peças vestidas: Storm Monk é o herói atual](../images/tutorial/bedrock_menu_worn.jpg)

### 4. Controles

Add-ons não podem criar teclas novas, então os poderes usam os controles normais:

| Controle | Ação |
|---|---|
| Golpear com a mão vazia (sem acertar nada) | Usar o poder selecionado |
| Agachar + golpear | Selecionar o próximo poder |
| Agachar duas vezes | Usar o poder selecionado (segure a segunda vez para poderes contínuos) |
| Pular no ar | Poder de pulo do herói |
| `/mvhc:act p1` … `/mvhc:act p9` | Usar o poder 1 a 9 |
| `/mvhc:act next` | Selecionar o próximo poder |
| `/mvhc:menu` | Menu do herói |
| `/mvhc:skills` | Árvore de habilidades |

Dica: associe `/mvhc:act p1` … `p5` às teclas de macro nas configurações de teclado do jogo e você terá teclas de poder como no Java.

![A tela Controls no jogo](../images/tutorial/bedrock_controls.jpg)

### 5. Jogue

O painel do herói mostra a sua vida, os cartões de poder (o selecionado fica destacado) e as barras do herói, como **Chi** no Storm Monk.

![Storm Monk usando Palm Strike, com o painel do herói](../images/tutorial/bedrock_hud_power.jpg)

Mais comandos: `/mvhc:skills` (árvore de habilidades), `/mvhc:photo` (modo foto), `/mvhc:accessibility reduce_motion on` (efeitos de tela mais suaves). A lista completa está em [Commands and Settings](../Commands-and-Settings.md).

### 6. Seus próprios heróis no Bedrock

Desde o add-on 1.0.4 você pode criar e carregar seus próprios heropacks no Bedrock, sem Java. Um heropack de Bedrock é um add-on próprio (um pacote de comportamento e um pacote de recursos) e usa o mesmo JSON de herói do Java. Comece pelo modelo e siga [Bedrock Heropacks](../Bedrock-Heropacks.md). O que funciona no Bedrock e o que ainda é diferente do Java está em [Bedrock Parity](../Bedrock-Parity.md).

### Relatar bugs

O add-on de Bedrock ainda é uma versão inicial. Se algo quebrar, relate na página do CurseForge com a sua versão do Bedrock, o herói e o poder que você usava e o que aconteceu. Uma captura de tela ajuda muito.
