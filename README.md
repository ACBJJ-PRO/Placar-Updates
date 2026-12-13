# ACBJJ Placar — canal de atualizações

Este repositório público é **somente um canal de distribuição** para o ACBJJ Display Manager.

- O código-fonte permanece no repositório privado [ACBJJ-PRO/Placar-e-Cronometro](https://github.com/ACBJJ-PRO/Placar-e-Cronometro).
- Cada release contém o instalador Windows e o manifesto `latest.json` consumido pelo botão **Verificar atualizações**.
- Os pacotes são assinados. O aplicativo confere a assinatura com a chave pública embutida no aplicativo antes de permitir a instalação.
- Nenhuma chave privada de assinatura deve ser enviada para este repositório.

As releases são publicadas automaticamente pelo GitHub Actions do repositório privado. Não faça upload manual de código-fonte ou de arquivos `.key` aqui.
