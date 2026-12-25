# Lyon para Windows

Aqui ficam os instaladores de três programas gratuitos para Windows, feitos por uma pessoa só e em português. Eles deixam o computador mais bonito e mais simples de usar. Dá para instalar só um ou todos.

| Programa | Para que serve |
| --- | --- |
| **Lyon Files** | Ver, abrir e organizar os seus arquivos e pastas. Faz o que o Explorador de Arquivos do Windows faz, com outro visual. Também abre e cria arquivos compactados, como `.zip`. |
| **Lyon Notes** | Escrever e ler textos, anotações e código. Parecido com o Bloco de Notas, com abas e recuperação do que você não salvou. |
| **Lyon Sland** | Põe no topo da tela uma pequena faixa, a **ilha**, onde mora o Lyon, um mascote de dois olhos. Também troca a barra de tarefas e o menu Iniciar por versões próprias. |

Se você nunca instalou um programa fora da loja do Windows, siga os passos abaixo na ordem.

## O que você precisa

- **Windows 10 ou 11 de 64 bits.** Para conferir: aperte a tecla Windows, digite `Sobre o seu PC` e aperte Enter. Em *Tipo de sistema* deve aparecer *64 bits*. Os programas são usados e testados no Windows 10; no Windows 11 eles ainda não foram testados.
- **Microsoft Edge WebView2.** É uma peça da Microsoft que quase todo computador já tem. Se faltar no seu, o instalador avisa.

- **Espaço livre:** cerca de 500 MB para o Lyon Sland. Os outros dois ocupam bem menos.

Não é preciso criar conta, pagar nem ser administrador do computador.

## Como baixar

1. Abra a página **[Releases](https://github.com/rickypablo2005/Lyon-Sland-Versoes/releases)**. *Release* é o nome que o GitHub dá a uma versão pronta para baixar.
2. Ache o programa que você quer e clique em **Assets**, se a lista de arquivos estiver fechada.
3. Clique no arquivo que termina em `-instalador.exe`. Ele vai para a sua pasta Downloads.

| Programa | Nome do arquivo |
| --- | --- |
| Lyon Files | `Lyon-Files-`*versão*`-instalador.exe` |
| Lyon Notes | `Lyon-Notes-`*versão*`-instalador.exe` |
| Lyon Sland | `LyonSland-`*versão*`-instalador.exe` |

Cada programa tem a versão dele, publicada em dias diferentes. Se não achar o que quer no alto da página, role para baixo. Quando o mesmo programa aparecer mais de uma vez, pegue o de número maior.

O arquivo de mesmo nome que termina em `.sha256` é opcional. Ele serve para [conferir se o download veio inteiro](#conferir-o-download).

## Como instalar

Os passos são os mesmos para os três.

1. Abra a pasta Downloads e dê dois cliques no arquivo.
2. Pode aparecer uma tela azul com **O Windows protegeu o computador**. Ela aparece porque estes programas não têm uma assinatura digital, que é paga. Clique em **Mais informações** e depois em **Executar assim mesmo**. Faça isso só com arquivos baixados desta página.
3. Clique em **Próximo**, escolha se quer um atalho na área de trabalho e clique em **Instalar**. O Lyon Sland pergunta também se deve **iniciar com o Windows**: marque se quiser que ele apareça toda vez que você ligar o computador.
4. No fim, deixe marcada a opção de abrir o programa e clique em **Concluir**.

Depois, para abrir de novo, aperte a tecla Windows e digite o nome do programa.

## Lyon Files: os seus arquivos

![Lyon Files com o menu de um arquivo .zip aberto](imagens/lyon-files.png)

### Primeiros passos

1. À esquerda ficam os lugares: **Início**, **Favoritos**, os discos e a **Lixeira**. Clique em um para entrar.
2. Dê dois cliques numa pasta para abrir. A seta no alto volta para a anterior.
3. Clique num arquivo e segure a **barra de espaço** para ver o que tem nele sem abrir. Ao soltar, a prévia fecha.
4. Clique com o **botão direito** num arquivo para copiar, renomear, excluir e ver as outras opções.
5. Para guardar uma pasta nos favoritos, entre nela e clique na **estrela** na barra de baixo.

### Arquivos compactados

Um arquivo `.zip` guarda vários arquivos em um só, ocupando menos espaço. *Extrair* é tirar de volta o que está dentro.

- **Ver o que tem dentro:** dê dois cliques. Ele abre como uma pasta.
- **Extrair:** botão direito › **Extrair aqui**. Aparece uma pasta com o conteúdo ao lado do arquivo.
- **Criar um:** botão direito num arquivo ou numa pasta › **Compactar**.

Quem faz isso é o **LyonZip**, que vem junto. Ele também aparece no botão direito do Explorador de Arquivos do Windows; no Windows 11, dentro de *Mostrar mais opções*. Ele abre `.zip`, `.7z`, `.rar`, `.tar`, `.gz`, `.bz2`, `.xz` e `.zst`, e cria `.zip`. Arquivos com senha ainda não abrem.

### Teclas úteis

| Teclas | O que fazem |
| --- | --- |
| Ctrl + F | Pesquisar. Em **Início**, procura no computador inteiro |
| Ctrl + T | Abrir uma aba |
| Ctrl + C, Ctrl + X, Ctrl + V | Copiar, recortar e colar |
| F2 | Renomear |
| Delete | Mandar para a Lixeira |
| Ctrl + Shift + N | Criar uma pasta |

## Lyon Notes: os seus textos

![Lyon Notes com um texto à esquerda e a leitura dele à direita](imagens/lyon-notes.png)

### Primeiros passos

1. Aperte **Ctrl + N** para começar uma nota ou **Ctrl + O** para abrir um arquivo que já existe.
2. Escreva. Cada arquivo fica numa aba.
3. Aperte **Ctrl + S** para salvar. Na primeira vez, escolha o nome e a pasta.
4. Se o computador desligar antes de salvar, abra o Lyon Notes de novo: ele tenta recuperar o que você escreveu. Mesmo assim, salve o que for importante.

Para abrir um texto direto da pasta, arraste o arquivo para a janela do Lyon Notes ou use o botão direito › **Abrir com** › **Lyon Notes**. O instalador não muda o programa que já abre os seus arquivos.

Arquivos `.md` (Markdown, um jeito simples de marcar títulos e listas num texto) têm três botões no alto: só ler, só escrever ou os dois lado a lado.

### Teclas úteis

| Teclas | O que fazem |
| --- | --- |
| Ctrl + F | Procurar no texto |
| F3 | Ir para o próximo resultado (Shift + F3 volta) |
| Ctrl + H | Procurar e substituir |
| Ctrl + G | Ir para uma linha pelo número |
| Ctrl + Shift + S | Salvar com outro nome. Se o nome já existir, ele pergunta antes de substituir |
| Ctrl + sinal de mais, Ctrl + sinal de menos | Aumentar e diminuir a letra |
| Ctrl + 0 | Voltar a letra ao tamanho normal |

## Lyon Sland: a ilha no topo da tela

![A ilha do Lyon fechada, com uma música tocando, e aberta na aba Início](imagens/lyon-sland.png)

Este guia vale da versão **1.0.111** em diante.

| Parte | O que é |
| --- | --- |
| **Ilha** | A faixa no topo da tela. Mostra a música que está tocando, o clima, o calendário, o uso do computador, avisos e um lugar para guardar arquivos por um instante. O Lyon reage ao que acontece. |
| **Dock** | A fileira de ícones embaixo, no lugar da barra de tarefas. Mostra os programas abertos e os que você fixou. |
| **Tela inicial** | Abre com a tecla Windows, no lugar do menu Iniciar. Procura programas, arquivos, configurações, contas e sites. |
| **Configurações rápidas** | Abrem com Windows + A: rede, volume, brilho, tema, energia e as notificações. |
| **Encaixe** | Opcional. Organiza as janelas lado a lado sozinho, sem uma cobrir a outra. |
| **Aura** | Opcional. Desenha uma borda colorida em volta da janela que você está usando. |
| **Wallpapers** | Troca o fundo da tela com Windows + W. Usa as suas imagens e também os fundos animados do Wallpaper Engine, um programa pago da Steam, se você tiver. |
| **Agentes** | Opcional. Para quem programa com Claude Code, Codex, Copilot ou Antigravity: a ilha mostra quando eles terminam ou pedem permissão. |

### A primeira vez que você abre

1. Leia os termos, marque **Li e aceito os termos de uso pessoal** e clique em **Continuar**.
2. Na etapa **Você**, diga como o Lyon pode chamar você, o seu aniversário e a sua cidade. Para a cidade, comece a digitar e escolha na lista. Tudo é opcional, e dá para preencher depois.
3. Escolha se quer os sons e se prefere menos animação.
4. Clique em **Abrir a ilha**.

O Lyon aparece no topo da tela e quatro balões mostram o básico. **A barra de tarefas do Windows some e a dock entra no lugar dela.** Isso é o esperado: ao fechar o Lyon, a barra volta.

### Os três gestos principais

- **Clique nos olhos do Lyon** para abrir ou fechar a ilha. Com ela aberta, gire a roda do mouse para trocar de aba.
- **Aperte a tecla Windows** para abrir a tela inicial. Digite o que procura e aperte Enter.
- **Clique no ícone do Lyon perto do relógio** e escolha **Preferências** para mudar qualquer coisa. O ícone fica na seta da dock, junto dos outros ícones pequenos.

### Escolher os programas da dock

![O menu de um programa da dock](imagens/lyon-sland-dock-menu.png)

A dock começa só com o que está aberto.

- **Fixar:** com o programa aberto, dê um clique rápido com o botão direito no ícone dele e escolha **Fixar na dock**. Ele fica ali mesmo depois de fechado.
- **Trocar:** no mesmo menu, escolha **Trocar por outro app**, procure o novo e clique nele. Ele entra no mesmo lugar.
- **Tirar:** escolha **Tirar da dock**.
- **Mexer em vários de uma vez:** escolha **Arrumar a dock** e arraste os programas da lista para baixo. Em cima de um ícone, troca. Entre dois, entra ali.

Cuidado: **segurar** o botão direito num ícone encerra o programa.

O Lyon Files também fixa: clique com o botão direito num programa e escolha **Fixar na dock do Lyon**.

### Trocar o fundo da tela

Aperte **Windows + W**. Os fundos aparecem em leque: escolha um e clique em **Aplicar**.

Para usar as suas imagens (JPG, PNG, WebP ou BMP):

- **Escolher no computador:** clique em **Imagens**, no alto, vá até o cartão com o sinal de mais e clique em **Escolher no PC**.
- **Arrastar:** segure a imagem com o mouse, aperte Windows + W sem soltar e largue a imagem nesse cartão.
- **Pela pasta:** ponha as imagens em *Imagens › Wallpapers*. Elas aparecem sozinhas. Se a pasta não existir, crie uma com esse nome.

O Lyon guarda uma cópia nessa pasta, e o seu arquivo fica onde estava.

### Deixar do seu jeito

Tudo fica em **Preferências**.

| Quero | Onde |
| --- | --- |
| Que o Lyon abra junto com o Windows | Visão geral › **Iniciar com o Windows** |
| Desligar os sons ou diminuir as animações | Visão geral |
| Mudar o nome, o aniversário ou a cidade do clima | Você |
| Trocar a roupa do Lyon | Mascote |
| Desligar as cenas das datas, a neve ou os fundos das estações | Datas e estações |
| **Ter de volta a barra de tarefas do Windows** | Tela e atalhos › Dock |
| **Ter de volta o menu Iniciar**, o Windows + A ou a caixa de volume do Windows | Tela e atalhos › Tela inicial |
| Ligar as janelas lado a lado ou a borda colorida | Encaixe e Aura |
| Ver as letras das músicas | Música e letras |
| Ligar ou desligar os avisos do WhatsApp na ilha | WhatsApp |
| Ligar o Claude Code, o Codex, o Copilot, o Antigravity ou o VS Code | Agentes › **Conectar** |

### Teclas do Lyon Sland

| Teclas | O que fazem |
| --- | --- |
| Windows | Abre e fecha a tela inicial |
| Windows + A | Configurações rápidas e notificações |
| Windows + W | Wallpapers |
| Windows + E | Lyon Files, se ele estiver fixado na dock |
| Windows + Alt + L | Abre e fecha a ilha |
| Windows + Alt + F | Abre a Prateleira, onde se guardam arquivos |
| Windows + Alt + P | Começa ou pausa 25 minutos de foco |

Com o **Encaixe** ligado, estas também funcionam:

| Teclas | O que fazem |
| --- | --- |
| Alt + setas | Vai para a janela daquele lado |
| Alt + Shift + setas | Leva a janela para aquele lado |
| Ctrl + Alt + setas | Muda o tamanho da janela |
| Alt + 1 a 9 | Vai para outra área de trabalho |
| Alt + Shift + 1 a 9 | Leva a janela para outra área |
| Alt + F | Tela cheia, ida e volta |
| Alt + Shift + Espaço | Solta a janela do Encaixe |
| Alt + T | Encaixa de novo |
| Alt + Shift + Q | Fecha a janela |
| Alt + Shift + P | Pausa ou volta o Encaixe inteiro |

### Datas do ano

Em doze datas, e também no Natal e no Ano-Novo, a ilha mostra uma cena curta, com som.

![As cenas que a ilha mostra em doze datas do ano](imagens/lyon-sland-datas.png)

As estações também aparecem: folhas caindo no outono, geada nas bordas da ilha no inverno e uma borboleta na cabeça do Lyon na primavera.

## Atualizar

- **Lyon Files e Lyon Notes:** baixe o instalador mais novo e instale por cima. Os seus favoritos e as suas notas continuam lá.
- **Lyon Sland:** ele procura versões novas sozinho e avisa na ilha um dia depois de elas saírem. Para ver na hora: **Preferências › Atualizações › Procurar agora**. As suas preferências continuam. Se você usa a **Aura** nas janelas de administrador, o Windows pode pedir a sua permissão uma vez: clique em **Sim**.

## Desinstalar

Aperte a tecla Windows, digite `Adicionar ou remover programas` e aperte Enter. Ache o programa na lista, clique nele e em **Desinstalar**. Os seus arquivos não são apagados.

No Lyon Sland, feche antes pelo ícone dele perto do relógio, em **Fechar Lyon Sland**, para a barra de tarefas voltar. Quem usa a Aura nas janelas de administrador vê um pedido de permissão do Windows, para tirar também essa parte.

## Quando algo não funciona

| O que acontece | O que fazer |
| --- | --- |
| O programa não abre, ou o instalador diz que falta o WebView2 | Baixe o *Evergreen Bootstrapper* em <https://developer.microsoft.com/microsoft-edge/webview2>, instale e tente de novo. |
| O navegador diz que o arquivo não é baixado com frequência | É o mesmo aviso da falta de assinatura. Na lista de downloads, escolha **Manter**, se você baixou daqui. |
| A pesquisa do Lyon Files não acha um arquivo | Em Início, ela usa a lista que o Windows faz dos seus arquivos. Num computador novo, essa lista leva algumas horas para ficar pronta. Você também pode entrar na pasta e pesquisar nela. |
| O Lyon Files diz que *a leitura do .rar parou no meio* | O arquivo está danificado. Baixe-o de novo. |
| *Extrair aqui* não aparece no Windows 11 | Clique com o botão direito e em *Mostrar mais opções*. |
| **Lyon Sland:** a barra de tarefas não voltou depois de fechar | Abra o Lyon e feche pelo ícone dele, em **Fechar Lyon Sland**. Se não resolver, aperte Ctrl + Shift + Esc, ache *Windows Explorer* e clique em **Reiniciar**. |
| **Lyon Sland:** a tecla Windows abre o menu antigo | Preferências › Tela e atalhos › Tela inicial, e ligue a tecla. Dentro de jogos em tela cheia o Lyon não interfere, de propósito. |
| **Lyon Sland:** a busca acha programas, mas não arquivos | Ela usa a mesma lista do Windows explicada acima. |
| **Lyon Sland:** Windows + W não mostra nenhum fundo | Adicione uma imagem sua, como explicado em [Trocar o fundo da tela](#trocar-o-fundo-da-tela). Para os fundos animados, instale o Wallpaper Engine pela Steam, abra-o uma vez e baixe ao menos um fundo na Oficina dele. |
| **Lyon Sland:** o botão de limpar a memória diz *PCOptimizer indisponível* | Ele depende de um programa à parte, que não vem no instalador. O resto da aba funciona sem ele. |
| Outro problema | No Lyon Sland, *Preferências › Diagnóstico* copia um resumo sem o seu nome nem as suas pastas. Abra a aba [Issues](https://github.com/rickypablo2005/Lyon-Sland-Versoes/issues) desta página, clique em *New issue* e conte o que aconteceu. É preciso ter uma conta no GitHub, e o que você escrever fica público. |

## Privacidade

- O **Lyon Files** e o **Lyon Notes** não mandam nada para a internet.
- O **Lyon Sland** não tem conta nem mede o que você faz. O nome, o aniversário e as preferências ficam no seu computador. Ele usa a internet para:
  - **O clima:** o que você digita ao procurar a cidade e a posição dela vão para o Open-Meteo.
  - **As letras:** o título, o artista, o álbum e a duração da música vão para o LRCLIB. Dá para desligar em Música e letras.
  - **As versões novas:** consulta esta página no GitHub. Dá para desligar em Atualizações.
  - **Separar a voz do cantor:** só se você ligar, baixa os arquivos necessários do GitHub e do PyPI. O som não sai do computador.
  - **A cota do Codex:** só se você usa o Codex, pergunta ao programa dele quanto resta.
  - **Pesquisar na web:** abre o seu navegador, só quando você escolhe um site na tela inicial.
- Os avisos do **WhatsApp** vêm ligados. O Lyon lê, no próprio computador, as notificações que o WhatsApp Desktop já mostra no Windows, com o nome e a prévia da mensagem. Nada disso é enviado. Para desligar: Preferências › WhatsApp.

## Conferir o download

Este passo é opcional. Ele mostra se o arquivo que você baixou é igual ao publicado.

1. Abra a pasta Downloads, clique na barra de endereço, digite `powershell` e aperte Enter.
2. Cole a linha abaixo, com o nome do seu arquivo, e aperte Enter:

   ```powershell
   Get-FileHash .\Lyon-Files-0.8.4-instalador.exe
   ```

3. Abra o arquivo `.sha256` com o Bloco de Notas. O código comprido deve ser igual ao que apareceu, sem contar maiúsculas e minúsculas.

## Licenças

As licenças das bibliotecas do LyonZip e da fonte do Lyon Notes são instaladas junto com cada programa. No Lyon Sland, os créditos e as licenças ficam na pasta `creditos`, dentro da pasta do programa.

O Lyon Sland é para uso pessoal.
