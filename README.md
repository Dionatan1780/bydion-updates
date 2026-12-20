# BYDION Tools 4.0.179 — atualização com câmeras ativas

[Baixar APK 4.0.179](https://github.com/Dionatan1780/bydion-updates/releases/download/v4.0.179/BYDION-4.0.179.apk) · [Release e anexos](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.179)

## Correção do atualizador

O botão **ATUALIZAR POR ADB** não exige mais desligar a Dashcam antes de baixar a próxima versão. O download continua com a gravação funcionando. Depois de verificar assinatura, tamanho e SHA do APK, inclusive a cópia enviada ao ADB, o BYDION solicita a finalização do clipe e pausa temporariamente a captura para instalar.

A instalação só é enviada quando o gravador terminou e a câmera foi liberada. Se uma captura não finalizar em até 20 segundos, a instalação é interrompida; não há liberação forçada da câmera. Cancelamento ou falha confirmada desfaz a pausa. A pausa tem limite para não ficar presa após um resultado incerto; o estado de instalação continua sendo consultado antes de repetir.

Permissões, contas, destinos de gravação e opções de Dashcam/Sentinela são preservados. Após substituir o APK, os modos automáticos já autorizados retomam pelas regras existentes do Android, do observador, de temperatura e da central. Uma prévia local aberta pode precisar ser fechada antes da instalação.

Atualizações automáticas em segundo plano continuam adiando enquanto há captura ativa; quando ocioso, o atualizador reserva a câmera para impedir uma nova captura durante a substituição. Mantenha a ignição e a central ligadas, com o carro estacionado, durante a atualização. Se a central apagar antes da instalação, a operação é adiada. Suporte remoto e fila de instalações continuam protegidos.

## Primeira instalação desta correção

**A versão antiga ainda possui o bloqueio antigo.** Para passar da 4.0.178 ou anterior para a 4.0.179, pare e salve a gravação uma vez e instale por cima. Você pode usar **ATUALIZAR BYDION → VERIFICAR AGORA → INSTALADOR ANDROID**, ou o APK acima pelo instalador/ATV Tools. Não desinstale nem limpe dados. Se usou PARAR E SALVAR e ele desativou o início automático antigo, reative a opção após instalar.

A nova pausa controlada do botão ADB vale para as atualizações seguintes, quando a 4.0.179 já estiver instalada. Não é possível remover uma condição do código antigo apenas trocando o arquivo do servidor.

## Validação e limites

83 testes Android em 10 suítes passaram, sem falhas, erros ou ignorados. Cobrem liberação após finalização, limite de espera, cancelamento, reserva sem interromper captura ativa, central apagada, nonce antigo, recebimento do novo pacote, script de instalação, gravador, início da base e Sentinela. Assinatura original e 22 classes da ponte JNI conferidas. Catálogos e permissões preservados.

O novo fluxo ainda precisa de ensaio físico no King. Não houve instalação ou alteração da central durante esta preparação. Os testes anteriores da 4.0.177 não comprovam este fluxo novo. GPS com ignição desligada, texto ACC do vídeo, YouTube e validação em outros modelos continuam pendentes.

Preços e pagamentos permanecem como na 4.0.178: completo R$ 100/ano, câmeras R$ 10/mês, somente loja R$ 60/ano; primeiro ano incluído no desbloqueio após aprovação. Site, servidor de pagamentos, YouTube e microG não foram alterados nesta compilação.

## Arquivo

- Pacote: com.bydion.tools
- Versão: 4.0.179
- Código: 219
- Tamanho: 101749016 bytes
- SHA-256: ffa77f7ca3166c4808ca84bae90cf51c2e8456f709fe4d646e71561f4e7b813d

[4.0.178](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.178) · [4.0.177](https://github.com/Dionatan1780/bydion-updates/releases/tag/v4.0.177) · [Todas as versões](https://github.com/Dionatan1780/bydion-updates/releases)
