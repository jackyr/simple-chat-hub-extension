<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Logo do Simple Chat Hub">
</p>

# Simple Chat Hub

**Pergunte uma vez. Confronte várias IAs.**

[Site](https://chathub.aipilot.cc/?lang=pt-BR) · [Perguntas frequentes](https://chathub.aipilot.cc/faq?lang=pt-BR) · [Feedback](https://chathub.aipilot.cc/feedback?lang=pt-BR) · [Histórico de alterações](https://chathub.aipilot.cc/changelog?lang=pt-BR)

[English](README.md) · [简体中文](README_CN.md) · [繁體中文](README_TW.md) · [Español](README_ES.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · **[Português](README_PT_BR.md)** · [日本語](README_JA.md) · [한국어](README_KO.md)

O Simple Chat Hub reúne lado a lado, em uma única janela, os sites do ChatGPT, Gemini, Claude, DeepSeek, Doubao, Kimi e de outras plataformas de IA. Escreva sua pergunta uma vez no campo comum e todas as plataformas respondem. Depois, use Resumir respostas: uma IA lê todas as respostas e mostra onde elas concordam, onde divergem e qual é a conclusão.

Você usa o site de cada plataforma com as contas em que já está conectado. Não precisa de chave API nem de conta no Simple Chat Hub.

![Simple Chat Hub com ChatGPT, Gemini e DeepSeek respondendo lado a lado à mesma pergunta de viagem, e o ChatGPT resumindo as respostas na coluna de resumo](screenshots/workspace-writing-pt-BR.png)

Interface real do produto

## Formas de usar

- **Aprender um conceito novo.** Leia várias explicações e exemplos lado a lado e continue perguntando onde a explicação for melhor.
- **Pesquisar e revisar materiais.** Entregue o mesmo material a várias IAs e use Resumir respostas para ver os pontos em comum e o que ainda precisa ser verificado.
- **Investigar um problema técnico.** Compare abordagens diferentes e aprofunde uma delas.

## Recursos

- **Uma pergunta, respostas lado a lado.** Envie a mesma pergunta a todas as plataformas do espaço atual; as respostas aparecem lado a lado nas próprias páginas das plataformas. Anexe arquivos selecionando, colando ou arrastando.
- **Resumir respostas.** Escolha uma plataforma para reunir todas as respostas em uma conclusão, os pontos em comum, as divergências e os cuidados a tomar. Compare de forma anônima e continue perguntando no resumo.
- **Continue em separado.** Cada plataforma mantém seu próprio contexto, então você pode continuar perguntando em qualquer uma delas.
- **Espaços por tarefa.** Salve combinações de plataformas para estudo, pesquisa ou programação e alterne com atalhos. Até 8 colunas, várias abas por coluna e larguras ajustáveis.
- **Biblioteca e otimização de prompts.** Insira instruções salvas com um clique e reescreva sua ideia com mais clareza.
- **Capturas longas.** Salve uma conversa completa de uma plataforma como imagem longa para ler no computador ou no celular.
- **Conversas salvas.** Salve os links das conversas atuais, a disposição das plataformas e o último resumo, e reabra tudo com um clique.
- **Links de abertura.** Abra o Hub com uma pergunta pelo Alfred, Raycast ou outro inicializador, e envie automaticamente ou apenas preencha.
- **Mais detalhes.** Mais de 30 plataformas de IA do mundo todo integradas, além de sites personalizados. Atalhos configuráveis, temas claro e escuro e 10 idiomas de interface.

## Aplicativo para computador

Os mesmos recursos da extensão, e mais:

- **Atalho global:** pressione ⌥⇧Space (Alt+Shift+Space no Windows e no Linux) em qualquer app para mostrar ou ocultar.
- **Janela própria:** não ocupa uma aba do navegador; ao fechar a janela, ele fica aguardando na barra de menus ou na bandeja.
- **Carregamento e login** O aplicativo para computador abre cada site diretamente, o que costuma tornar o carregamento e o login mais estáveis.

[Baixar o aplicativo para computador (Windows / macOS / Linux)](https://chathub.aipilot.cc/?lang=pt-BR#download)

## Instalação

**Aplicativo para computador** · Windows / macOS / Linux

[Baixar aplicativo](https://chathub.aipilot.cc/?lang=pt-BR#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

Os instaladores para macOS e Windows ainda não foram assinados com um certificado de desenvolvedor, e a versão para macOS também não foi autenticada pela Apple. Ao instalar ou abrir o aplicativo pela primeira vez, o sistema pode informar que não consegue verificar o desenvolvedor ou o editor. Baixe os instaladores na página oficial de downloads ou na seção GitHub Releases deste projeto. No macOS, abra o DMG e mova o app para Aplicativos. Se a primeira abertura for bloqueada, confirme que confia na origem do download e abra Ajustes do Sistema → Privacidade e Segurança. Role até Segurança e escolha Abrir Mesmo Assim; confirme a abertura e autentique-se se solicitado.

Instale a extensão pela loja oficial do seu navegador:

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

Para instalar offline, baixe um pacote da [lista de arquivos do repositório](https://github.com/jackyr/simple-chat-hub-extension): `.crx.zip` para Chrome / Edge ou `.xpi.zip` para Firefox. Extraia o arquivo antes de instalar. A instalação manual está sujeita às restrições do navegador e do sistema operacional; recomendamos as lojas oficiais.

## Primeiros passos

1. Depois de instalar, clique no ícone do Simple Chat Hub na barra de ferramentas do navegador (fixe o ícone para ter acesso rápido).
2. Entre nas plataformas que você usa, em cada coluna. Se uma plataforma não conseguir fazer login na coluna, clique no ícone de aviso na aba dela, faça login em uma nova aba e volte.
3. Pergunte no campo comum e leia as respostas lado a lado; quando quiser uma conclusão, abra Resumir respostas na barra lateral.

A extensão é gratuita. Contas, assinaturas, limites de uso e requisitos de rede são definidos por cada plataforma. O preenchimento e o envio automáticos dependem do site de cada plataforma; após uma reformulação, pode ser preciso enviar manualmente por um tempo enquanto adaptamos por atualizações de configuração. O envio de anexos também depende da plataforma. Os resumos são gerados pela plataforma que você escolher, então confira as conclusões importantes.

## Abrir o Hub pelo Alfred ou outro inicializador

1. Passe o cursor sobre o espaço desejado na barra lateral e escolha **Copiar link de abertura** no menu.
2. Cole o link na ação de URL do inicializador. Ele já inclui o endereço do Hub da sua instalação e as plataformas selecionadas.
3. Configure o inicializador para substituir `{query}` pela pergunta, codificada para URL uma única vez, e abrir uma **nova aba** no navegador e perfil em que a extensão está instalada.
4. O link copiado inclui `send=1` para enviar a pergunta quando as plataformas estiverem prontas. Remova `send=1` para preencher o campo compartilhado sem enviar.

Use o link que você copiou: os endereços das extensões variam entre navegadores, perfis e formas de instalação. Consulte as [perguntas frequentes do site](https://chathub.aipilot.cc/faq?lang=pt-BR#launch-link) para saber mais.

## Plataformas

As plataformas integradas incluem ChatGPT, Gemini, Claude, DeepSeek, Copilot, Grok, Perplexity, Qwen, Kimi, Doubao, Yuanbao, Mistral, Meta e Z.ai, entre outras. Você também pode adicionar sites personalizados nas configurações.

A extensão oferece suporte a todas as plataformas integradas no momento. As configurações de privacidade do navegador e mudanças nas regras de acesso dos sites podem afetar o carregamento e o login.

[Ver todas as plataformas compatíveis e os problemas conhecidos](https://chathub.aipilot.cc/platforms?lang=pt-BR)

## Dados e privacidade

Seus dados pessoais, incluindo espaços, entradas da biblioteca de prompts e links para conversas salvas, são armazenados localmente. As perguntas e os anexos são enviados às plataformas de IA que você escolher.

Resumir respostas lê localmente as respostas das plataformas e as envia diretamente para a plataforma que você escolher para resumir, nunca pelos servidores do Simple Chat Hub.

Usamos o Google Analytics para coletar anonimamente estatísticas básicas de uso da interface (como cliques em botões e atalhos de teclado) e de erros, para melhorar o produto.

Ao otimizar um prompt, o texto digitado é enviado aos servidores do Simple Chat Hub para processamento. Não coletamos nem armazenamos esse texto.

[Quem recebe as respostas para o resumo?](https://chathub.aipilot.cc/faq?lang=pt-BR#summary) · [Quais dados o SCH coleta?](https://chathub.aipilot.cc/faq?lang=pt-BR#privacy)

## Feedback

Relate um problema ou sugira uma melhoria pela [página de feedback](https://chathub.aipilot.cc/feedback?lang=pt-BR) ou pelo [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues). Ao relatar um erro, informe a plataforma, o navegador, a versão da extensão e os passos para reproduzi-lo.

## Doações

Desenvolver e manter a extensão exige tempo e esforço. Se você gosta dela ou a considera útil, me pague um café!

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | WeChat                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="WeChat"> |

## Apoiadores

Obrigado a quem apoia o projeto! Seu apoio ajuda a manter o desenvolvimento.

[Ver a lista de apoiadores](DONORS.md)
