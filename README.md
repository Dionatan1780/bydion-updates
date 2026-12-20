# BYDION Tools 4.0.178 — 20/12/2026

[Baixar APK 4.0.178](https://github.com/Dionatan1780/bydion-updates/releases/download/v4.0.178/BYDION-4.0.178.apk) · [Release e anexos](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.178)

Instale por cima, sem desinstalar nem limpar dados, com a central ligada e o carro estacionado. No aplicativo, use **ATUALIZAR BYDION → VERIFICAR AGORA**. A instalação por ADB requer autorização prévia. Versões antigas com limite de 50 MiB precisam instalar o APK manualmente uma vez.

## Planos

| Plano | Valor | Período |
|---|---:|---|
| Loja + câmeras | R$ 100 | 12 meses |
| Somente câmeras | R$ 10 | 1 mês |
| Somente loja | R$ 60 | 12 meses |

Primeiro desbloqueio com BYDION: primeiro ano do pacote completo incluído após aprovação do atendimento. A cortesia não é renovada automaticamente. O pagamento compra o período escolhido, sem débito recorrente automático. Assinaturas próprias dos aplicativos são separadas.

O plano de loja libera downloads da loja e não libera câmeras. O mensal libera câmeras e não libera a loja. Quando termina a validade das câmeras, o acesso remoto ao vivo e às gravações fica indisponível até a renovação confirmada. Os aplicativos já instalados e as gravações existentes são preservados. As câmeras originais do veículo não são desativadas por esta cobrança.

## Preservação e pagamento

Licenças e períodos já pagos, primeiro ano incluído, revogações administrativas e pedidos já emitidos são preservados. Cobranças emitidas antes da mudança podem conservar o valor original; confira o valor antes de pagar. Novos pedidos mensais são de R$ 10. A liberação depende da confirmação do provedor no servidor; nenhum dado de cartão é tratado pela central.

Site e servidor de pagamentos foram atualizados. No celular, abra [Meu BYDION](https://bydion-painel.pages.dev/meu-bydion/) e escolha **Assinatura BYDION**. Esta versão atualiza também os preços e as três opções na central.

## Validação

- 5 testes Android das telas de ativação/pagamento passaram.
- 78 testes web e 21 testes do Worker gerado passaram.
- 28 verificações SQL locais passaram, incluindo separação de planos, vencimento, renovação, preservação de tempo pago, repetição de confirmação e isolamento de contas.
- Três cobranças técnicas pendentes foram conferidas no servidor com os valores e períodos corretos; nenhum pagamento real foi executado e nenhuma licença foi concedida por esses testes.
- Os 82 arquivos públicos do site foram conferidos; somente seis arquivos de preços/interface/cache mudaram.
- Assinatura original, integridade do APK, catálogo inalterado e 22 classes da ponte JNI verificados.

## Sentinela e limites conhecidos

Mantém a correção de recuperação autorizada do Sentinela da 4.0.177 e as melhorias anteriores de DRL nos perfis BYD compatíveis, diagnóstico do microG e sinalização inicial das câmeras. YouTube, microG e catálogos não foram atualizados nesta compilação.

Na 4.0.177, o King gravou um clipe de 3 min 51,68 s com ignição desligada, tela apagada, USB ligado e câmeras acessíveis pelo celular; ao religar, a tela acendeu sozinha e a Dashcam retomou. Esse teste físico é da 4.0.177. A 4.0.178 foi testada no computador e ainda não foi instalada no King.

**Pendentes:** GPS com a ignição desligada, texto ACC da gravação, ensaio após recriação do processo, noite inteira, 4G e outros modelos. Não há comprovação de abertura instantânea das câmeras nem de correção do travamento do YouTube após um minuto.

## Arquivo

- Pacote: com.bydion.tools
- Versão: 4.0.178
- Código: 218
- Tamanho: 101744920 bytes
- SHA-256: 63196795d0a543e867a4729a3f2ea07cbf5c806ac8cf58776459936a52ea66e1

[4.0.177](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.177) · [4.0.171](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.171) · [Todas as versões](https://github.com/Dionatan1780/bydion-updates/releases) · [Como funciona o canal de atualizações](https://github.com/Dionatan1780/bydion-updates/blob/main/ATUALIZACOES.md)
