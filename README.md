# Group Volume Manager: instaladores

Este repositório guarda só os instaladores do **Group Volume Manager**, uma aplicação para Windows que junta programas em grupos e muda o volume de cada grupo com atalhos e com as teclas de volume do teclado.

## O que faz

- Junta aplicações em grupos, como Música, Jogos ou Comunicação, e muda o volume de cada grupo sem mexer no volume geral do Windows.
- Controla cada grupo com atalhos globais e com as teclas de volume do teclado. Passado o tempo que escolheres, as teclas voltam ao volume geral.
- Silencia um grupo inteiro ou só uma aplicação.
- Escolhe o dispositivo de saída do Windows e, se quiseres, um para cada grupo.
- Continua na bandeja quando fechas a janela e pode iniciar com o Windows.

## Novidades

A versão atual e as duas anteriores, tal como na janela das novidades da aplicação.

### Versão 1.2.15 (2/01/2027)

**Adicionado**

- Escolhe o dispositivo de saída do Windows numa lista por baixo do volume geral.
- Dá um dispositivo de saída a cada grupo, em «Editar grupo»: por exemplo, os jogos nas colunas e o Discord nos headsets. O cartão mostra o dispositivo escolhido e avisa se estiver desligado ou se uma aplicação continuar noutro.
- Quando uma aplicação sai do grupo, volta ao dispositivo que tinha antes. Se mudares o dispositivo dela no Windows, a tua escolha mantém-se.

**Melhorado**

- As teclas dos atalhos aparecem em português, por exemplo «Espaço» e «Seta esquerda».
- O Narrador diz se o volume geral está silenciado.
- A janela gasta menos quando uma aplicação muda o próprio volume muitas vezes seguidas.
- O volume que cada aplicação tinha antes do grupo é gravado logo.
- Um ficheiro de configuração demasiado grande é recusado ao importar.

**Corrigido**

- Numa chamada, o Discord pode baixar as outras aplicações enquanto alguém fala. O grupo já não toma essa descida temporária como o seu volume. Antes, com a janela aberta, podia ir ficando cada vez mais baixo.
- Ao trocar de dispositivo no Windows (por exemplo, de colunas para auscultadores), uma aplicação já não fica sem som nem com o volume do grupo no outro dispositivo.
- Um grupo silenciado continua silenciado se o programa abrir com outro dispositivo.
- Uma aplicação com um erro já não impede as outras de aparecerem.
- Se o Windows falhar ou recusar por momentos uma mudança de dispositivo, o programa volta a tentar.
- O que muda durante o fecho do programa fica gravado.
- A janela já não abre maior do que o ecrã.
- Se mudares o nome de um dispositivo no Windows, o nome novo aparece no programa.
- Desinstalar ou atualizar enquanto o programa está a abrir já não o deixa para trás.

### Versão 1.2.14 (31/12/2026)

**Adicionado**

- As aplicações de cada grupo aparecem por ordem alfabética. Em «Editar grupo» podes escolher a ordem «Manual» e subir ou descer cada uma.

**Corrigido**

- Mudar uma aplicação em 1% no misturador do Windows já muda a barra do grupo. Antes, diferenças de 1% eram ignoradas, e o grupo podia mostrar 98% com a aplicação a 99%.
- O silêncio de um grupo fica guardado quando fechas o programa e vale para as aplicações que juntares ao grupo já abertas. Se reativares o som no misturador do Windows, o grupo também deixa de estar silenciado.
- Uma aplicação silenciada pelo grupo que mude para outro grupo enquanto está fechada volta a ter som quando abrir.
- Uma aplicação que põe o próprio volume ao abrir já não muda o do grupo: nos primeiros 3 segundos fica com o volume que escolheste.
- Uma aplicação que saiu do grupo só volta ao volume anterior se ainda tiver exatamente o volume do grupo.
- Desligar «Iniciar com o Windows» nas Definições mantém-se depois de atualizar.
- Ao desinstalar, o aviso inclui as aplicações fechadas que ficaram silenciadas.
- Se não der para guardar uma cópia das definições, a aplicação diz-te. Nesse caso, importar não substitui os teus grupos.

**Melhorado**

- As Definições estão divididas em três separadores (Volume, Aplicação, Ajuda e dados), com as opções em cartões lado a lado e um cartão novo que diz o que fica guardado e para onde vai.
- A janela «Editar grupo» tem dois cartões: o do grupo (nome, cor e atalho) e o das aplicações, numa lista só, com procura quando são muitas. O ficheiro e a opção da pasta aparecem ao abrir cada linha, e adicionar aplicações tem uma vista própria.
- Textos e nomes mais claros: por exemplo, «Procurar aplicações com som» em vez de «Atualizar sessões», e «Eliminar» para apagar um grupo.
- As cópias antigas das definições são limpas: ficam as 5 mais recentes de cada tipo.

### Versão 1.2.13 (30/12/2026)

**Adicionado**

- Nas Definições, o botão «Reportar um erro» abre uma issue no GitHub já preenchida com a versão, o Windows e o registo de erros sem dados pessoais, para a poderes rever e enviar.

## Requisitos

- Windows 10 (versão 1809 ou mais recente) ou Windows 11, de 64 bits.
- Não é preciso instalar o .NET nem ter permissões de administrador.

## Como instalar

1. Abre a página de [Releases](https://github.com/joaosaraiva1998/gvm-releases/releases/latest).
2. Descarrega o ficheiro `GroupVolumeManager_Setup.exe` da versão mais recente. Se preferires, descarrega o ficheiro `.zip` da mesma versão, que traz o instalador e o README.
3. Confirma a integridade (opcional, ver [SECURITY.md](SECURITY.md)).
4. Executa o instalador.

## Aviso do Windows

O instalador não está assinado digitalmente, por isso o Windows (SmartScreen) pode mostrar um aviso. Escolhe **Mais informações** e depois **Executar mesmo assim**, apenas se tiveres descarregado o ficheiro desta página.

## Atualizações

A aplicação procura uma versão nova ao abrir e uma vez por dia na última Release deste repositório. A partir da versão 1.2.9, instala-a sozinha, em segundo plano, depois de confirmar a assinatura e o SHA-256, e só quando estás sem usar o rato nem o teclado há 3 minutos e sem janelas de diálogo abertas. A aplicação fecha e volta a abrir no ecrã, com as novidades, e os teus grupos e definições mantêm-se. Se a instalação falhar, a aplicação mostra a pergunta com as novidades. A opção «Atualizar automaticamente» pode ser desligada nas Definições, e o botão «Procurar agora» pergunta sempre antes de instalar. As versões anteriores à 1.2.9 perguntam antes de instalar.

## Reportar um erro

Nas Definições, o botão «Reportar um erro» (a partir da versão 1.2.13) abre uma janela onde descreves o problema e vês tudo o que vai ser enviado: a tua descrição, a versão da aplicação, a versão do Windows e os avisos e erros mais recentes do registo. O botão «Abrir no GitHub» abre uma issue já preenchida no navegador. Ao abrir, o texto segue para a página do GitHub, mas nada fica publicado até confirmares no GitHub.

Precisas de uma conta no GitHub, e a issue fica pública. No registo, o nome de utilizador, a pasta pessoal, o nome do PC e os emails são trocados por marcadores. Revê o texto antes de o enviares.

## Privacidade

Os grupos e as definições ficam no teu PC, em `%APPDATA%\GroupVolumeManager`. A aplicação não tem conta, publicidade nem estatísticas de uso. Só contacta o GitHub, para procurar e transferir versões novas, e não envia dados teus sozinha. Um relatório de erro só segue para o GitHub quando carregas em «Abrir no GitHub».

## Código

O código-fonte não está neste repositório.
