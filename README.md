# Group Volume Manager: instaladores

Este repositório guarda só os instaladores do **Group Volume Manager**, uma aplicação para Windows que junta programas em grupos e muda o volume de cada grupo com atalhos e com as teclas de volume do teclado.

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

A aplicação procura uma versão nova ao abrir e uma vez por dia na última Release deste repositório. A partir da versão 1.2.9, instala-a sozinha, em segundo plano, depois de confirmar a assinatura e o SHA-256, e só quando estás sem usar o rato nem o teclado há 3 minutos e sem janelas de diálogo abertas. A aplicação fecha e volta a abrir no ecrã, com as novidades, e os teus grupos e definições mantêm-se. Se a instalação falhar, a aplicação mostra a pergunta com as novidades. A opção "Atualizar automaticamente" pode ser desligada nas Definições, e o botão "Procurar agora" pergunta sempre antes de instalar. As versões anteriores à 1.2.9 perguntam antes de instalar.

## Privacidade

Os grupos e as definições ficam no teu PC, em `%APPDATA%\GroupVolumeManager`. A aplicação só contacta o GitHub, para procurar e transferir versões novas, e não envia dados teus.

## Código

O código fonte não está neste repositório.
