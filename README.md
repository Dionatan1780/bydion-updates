# BYDION Tools 4.0.177 — 20/12/2026

[Baixar APK 4.0.177](https://github.com/Dionatan1780/bydion-updates/releases/download/v4.0.177/BYDION-4.0.177.apk) · [Release e anexos](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.177)

Instale por cima, sem desinstalar nem limpar dados, com a central ligada e o carro estacionado. Nas versões compatíveis, use **ATUALIZAR BYDION → VERIFICAR AGORA**. A instalação por ADB requer autorização prévia. Versões antigas com limite de 50 MiB precisam instalar o APK manualmente uma vez.

## Correções e melhorias

- Sentinela: corrige uma solicitação de recuperação autorizada que era ignorada quando o serviço já estava aberto aguardando. A recuperação confere novamente a ignição e a autorização; tentativas duplicadas não prolongam o prazo de estacionamento.
- Mantém as melhorias da 4.0.176: DRL nos perfis BYD compatíveis, diagnóstico do microG e reinstalação explícita da mesma versão quando a assinatura confere, além dos ajustes na sinalização inicial das câmeras e na consulta das pastas de gravação.
- Conta vinculada, permissões válidas, gravações e destinos existentes são preservados. Autorizações Android continuam dependendo da confirmação do proprietário.
- YouTube, microG e catálogos não foram alterados nesta compilação. Esta versão não é uma correção comprovada do travamento do YouTube após um minuto.

## Verificação

40 testes Android direcionados em cinco suítes passaram, incluindo sete novos testes de regressão. Assinatura original, integridade do APK e 22 classes da ponte JNI conferidas. O código web não foi alterado nesta compilação.

No King Android 10, estacionado e no Wi-Fi, o teste confirmou tela apagada, USB ligado e câmeras acessíveis pelo celular com a ignição desligada. O cartão SD foi recuperado automaticamente e o Sentinela gravou um clipe de **3 min 51,68 s**, decodificado integralmente sem erros no computador. Ao religar, a tela acendeu sozinha, a base voltou online, a Dashcam retomou e o Sentinela ficou armado.

## Pendências e limites

- **GPS com a ignição desligada ainda pendente:** neste teste, o firmware desligou a localização; ela voltou ao religar a ignição.
- O texto **ACC: ligado** apareceu no clipe de estacionamento e precisa de revisão.
- A correção da recuperação após recriação do processo passou nos testes no computador; o teste físico bem-sucedido não recriou o processo.
- Não houve validação desta versão durante uma noite inteira, no 4G do veículo ou em outros modelos. Não há medição que comprove abertura instantânea das câmeras.

## Arquivo

- Pacote: com.bydion.tools
- Versão: 4.0.177
- Código: 217
- Tamanho: 101744920 bytes
- SHA-256: f1c3c65df547aa913cee1b81f737bf561433e98daa7235aa23faf2fe81cf4549

## Histórico

[4.0.171](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.171) · [4.0.167](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.167) · [Todas as versões](https://github.com/Dionatan1780/bydion-updates/releases)

[Como funciona o canal de atualizações](https://github.com/Dionatan1780/bydion-updates/blob/main/ATUALIZACOES.md)
