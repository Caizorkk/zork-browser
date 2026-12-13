<p align="center"><img src="icone.png" width="120" alt="Ícone do Zork Browser"></p>

<h1 align="center">Zork Browser</h1>

<p align="center">Navegador leve para Windows 11, com visual limpo e controle de desempenho.</p>

<p align="center"><a href="../../releases"><b>Baixar o instalador</b></a></p>

> **Versão de teste.** O Zork ainda está em desenvolvimento. Use primeiro sem contas importantes, senhas ou compras.

## O que ele tem

- Abas no topo ou em uma barra lateral, à sua escolha
- Temas claro e escuro, ou igual ao do Windows
- Bloqueio de anúncios e rastreadores, com exceções por site
- Meta de memória e suspensão de abas paradas
- Usuários locais com abas, histórico e logins separados
- Nova guia com paisagem, relógio e logo que você posiciona como quiser
- Janela privada com visual próprio e bloqueio de captura de tela
- Histórico com pesquisa, zoom por site e divisão de tela

## Instalar

1. Abra a página de [versões](../../releases) e baixe o instalador da versão mais recente (`Zork-Browser-...-Setup-x64.exe`).
2. Se você usa a versão 0.4.1 ou mais antiga, **reinicie o computador** antes de atualizar. Essas versões podem continuar rodando escondidas depois de fechadas e impedir a instalação. Isso foi corrigido.
3. Execute o instalador.

**Precisa de:** Windows 11 de 64 bits e do Microsoft Edge WebView2, que já vem no Windows 11. Se ele faltar, baixe no [site da Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

**Aviso do Windows:** o instalador ainda não tem assinatura digital, então o Windows pode mostrar um alerta. Baixe somente por esta página e confira o código do arquivo no PowerShell:

```powershell
Get-FileHash .\Zork-Browser-*-Setup-x64.exe
```

O resultado deve ser igual ao que está no `SHA256SUMS.txt` da versão.

## Privacidade

O Zork não tem conta online nem telemetria própria. Histórico, favoritos e usuários ficam no seu computador. O motor WebView2, os sites e o buscador que você usa seguem as políticas deles.

## Problemas e ideias

Conte em [Issues](../../issues) o que aconteceu, a versão do Zork e a do Windows. Não envie senhas nem dados pessoais.

## Código e licenças

Este repositório distribui somente o instalador. O código do Zork não está publicado aqui. As licenças dos componentes de terceiros ficam no navegador, em **Menu → Sobre**. O bloqueio de anúncios usa o [adblock-rust](https://github.com/brave/adblock-rust), com licença MPL 2.0.
