# Lyon para Windows

Aqui ficam os instaladores de três programas gratuitos para Windows, feitos por uma pessoa só e em português. Eles deixam o computador mais bonito e mais simples de usar. Dá para instalar só um ou todos.

| Programa | Para que serve |
| --- | --- |
| **Lyon Files** | Ver, abrir e organizar os seus arquivos e pastas. Faz o que o Explorador de Arquivos do Windows faz, com outro visual. Também abre e cria arquivos compactados, como `.zip`. |
| **Lyon Notes** | Escrever e ler textos, anotações e código. Parecido com o Bloco de Notas, com abas e recuperação do que você não salvou. |
| **Lyon Sland** | Uma pequena faixa no topo da tela com o Lyon, um mascote de dois olhos. Mostra a música, o clima, o calendário e avisos. |

Se você nunca instalou um programa fora da loja do Windows, siga os passos abaixo na ordem.

## O que você precisa

- **Windows 10 ou 11 de 64 bits.** Para conferir: aperte a tecla Windows, digite `Sobre o seu PC` e aperte Enter. Em *Tipo de sistema* deve aparecer *64 bits*. Os programas são usados e testados no Windows 10; no Windows 11 eles ainda não foram testados.
- **Microsoft Edge WebView2.** É uma peça da Microsoft que quase todo computador já tem. Se faltar no seu, o instalador avisa.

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

Se um deles não estiver na página, ainda não foi publicado.

O arquivo de mesmo nome que termina em `.sha256` é opcional. Ele serve para [conferir se o download veio inteiro](#conferir-o-download).

## Como instalar

Os passos são os mesmos para os três.

1. Abra a pasta Downloads e dê dois cliques no arquivo.
2. Pode aparecer uma tela azul com **O Windows protegeu o computador**. Ela aparece porque estes programas não têm uma assinatura digital, que é paga. Clique em **Mais informações** e depois em **Executar assim mesmo**. Faça isso só com arquivos baixados desta página.
3. Clique em **Próximo**, escolha se quer um atalho na área de trabalho e clique em **Instalar**.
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

Para abrir um texto direto da pasta, use o botão direito › **Abrir com** › **Lyon Notes**. O instalador não muda o programa que já abre os seus arquivos.

Arquivos `.md` (Markdown, um jeito simples de marcar títulos e listas num texto) têm três botões no alto: só ler, só escrever ou os dois lado a lado.

## Lyon Sland: a ilha no topo da tela

A versão que está aqui é a **1.0.23, antiga**. Ela tem só a ilha, algumas saudações usam o nome do autor e o clima é só da cidade dele. Uma versão bem maior, com uma barra de programas e uma tela inicial próprias, está em preparo e será publicada nesta página.

Se quiser experimentar a de agora:

1. Instale e abra. Leia os termos, marque que aceita e clique em **Abrir a ilha**.
2. Clique nos olhos do Lyon, no topo da tela, para abrir e fechar a ilha.
3. Para mudar as opções ou fechar, clique com o botão direito no ícone do Lyon, perto do relógio.

Quando a versão nova sair, o Lyon avisa na própria ilha.

## Atualizar

- **Lyon Files e Lyon Notes:** baixe o instalador mais novo e instale por cima. Os seus favoritos e as suas notas continuam lá.
- **Lyon Sland:** ele procura versões novas sozinho.

## Desinstalar

Aperte a tecla Windows, digite `Adicionar ou remover programas` e aperte Enter. Ache o programa na lista, clique nele e em **Desinstalar**. Os seus arquivos não são apagados.

## Quando algo não funciona

| O que acontece | O que fazer |
| --- | --- |
| O programa não abre, ou o instalador diz que falta o WebView2 | Baixe o *Evergreen Bootstrapper* em <https://developer.microsoft.com/microsoft-edge/webview2>, instale e tente de novo. |
| O navegador diz que o arquivo não é baixado com frequência | É o mesmo aviso da falta de assinatura. Na lista de downloads, escolha **Manter**, se você baixou daqui. |
| A pesquisa do Lyon Files não acha um arquivo | Em Início, ela usa a lista que o Windows faz dos seus arquivos. Num computador novo, essa lista leva algumas horas para ficar pronta. Você também pode entrar na pasta e pesquisar nela. |
| *Extrair aqui* não aparece no Windows 11 | Clique com o botão direito e em *Mostrar mais opções*. |
| Outro problema | Abra a aba [Issues](https://github.com/rickypablo2005/Lyon-Sland-Versoes/issues) desta página, clique em *New issue* e conte o que aconteceu. É preciso ter uma conta no GitHub, e o que você escrever fica público. |

## Privacidade

- O **Lyon Files** e o **Lyon Notes** não mandam nada para a internet.
- O **Lyon Sland** consulta o clima no Open-Meteo, as letras das músicas no LRCLIB e as versões novas no GitHub.

## Conferir o download

Este passo é opcional. Ele mostra se o arquivo que você baixou é igual ao publicado.

1. Abra a pasta Downloads, clique na barra de endereço, digite `powershell` e aperte Enter.
2. Cole a linha abaixo, com o nome do seu arquivo, e aperte Enter:

   ```powershell
   Get-FileHash .\Lyon-Files-0.8.1-instalador.exe
   ```

3. Abra o arquivo `.sha256` com o Bloco de Notas. O código comprido deve ser igual ao que apareceu, sem contar maiúsculas e minúsculas.

## Licenças

As licenças das bibliotecas do LyonZip e da fonte do Lyon Notes são instaladas junto com cada programa.
