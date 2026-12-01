# AURA Launcher

AURA é um launcher Android nativo, desenvolvido em Kotlin e Jetpack Compose. Esta variante prioriza reduzir permissões sensíveis.

## Versão 0.5.2 — variante sem acesso a notificações

A tela de configurações não oferece mais botão para ativar acesso às notificações. O serviço não está registrado no manifesto desta variante.

Esta variante remove o serviço de leitura de notificações do AndroidManifest. O AURA não deve solicitar acesso especial às notificações nem ler mensagens, códigos de autenticação ou alertas bancários. Os indicadores de notificações ficam indisponíveis.

**Importante:** remover essa permissão não garante que o Play Protect deixe de exibir avisos. O Play Protect considera também a origem da instalação, a assinatura, a reputação e outros sinais. O APK gerado como debug continua sendo uma compilação de desenvolvimento, não uma versão certificada pela Play Store.

## Recursos

- Tela inicial padrão pelo fluxo oficial do Android.
- Home com relógio, data, busca, favoritos, recentes, pastas e dock.
- Biblioteca de aplicativos com busca, filtros, favoritos e apps ocultos.
- Ações por toque longo: fixar, favoritar, ocultar, informações e solicitação de desinstalação pelo Android.
- Widgets Android reais, com posicionamento e redimensionamento quando o provedor permite.
- Pacotes de ícones compatíveis com appfilter.xml ADW/Nova.
- Gestos configuráveis, temas Graphite/AMOLED e personalização de ícones.
- Papel de parede personalizado pelo seletor do Android.
- Backup/restauração local de preferências e personalizações.

## Privacidade

- Esta variante não declara serviço Notification Listener no manifesto.
- O manifesto não declara permissão INTERNET, acesso a contatos, localização, câmera ou leitura ampla de arquivos.
- A seleção de imagens é feita pelo seletor do sistema e a imagem é mantida no armazenamento privado.
- Não há conta, analytics ou SDK de publicidade.
- Widgets são fornecidos por outros aplicativos e seu conteúdo é responsabilidade dos respectivos provedores.

## Build e testes

Requisitos: Android Studio, JDK 17 e Android SDK 35.

~~~bash
gradle testDebugUnitTest
gradle assembleDebug
~~~

O APK debug é destinado a testes. Antes de distribuição pública, é necessário validar em aparelhos reais, gerar uma versão release assinada e seguir as políticas aplicáveis da loja.

## Limitações

- Papel de parede não incluído no backup.
- Widgets podem precisar ser adicionados novamente em outro aparelho.
- Alguns provedores não permitem redimensionamento.
- CI e testes automatizados não substituem testes físicos.

## Licença

Ainda não foi escolhida uma licença. Não redistribua cópias modificadas presumindo uma licença que não foi declarada.
