<p align="center">
  <img src="apps/mobile/store-assets/destaque-1024x500.png" alt="Afetilu — diário local-first para familiares e cuidadores de pessoas autistas" width="760">
</p>

# Afetilu

Aplicativo gratuito e **100% local-first** para familiares e cuidadores de pessoas autistas registrarem observações do dia a dia e levarem um resumo descritivo em PDF às consultas. Todos os dados ficam cifrados somente no aparelho — sem conta, sem nuvem e sem telemetria.

Site oficial: **[afetilu.vercel.app](https://afetilu.vercel.app)**

## Capturas de tela

<table>
  <tr>
    <td align="center"><img src="apps/mobile/store-assets/capturas/pt-BR/01-inicio.jpg" width="210" alt="Tela inicial do Afetilu com atalhos de registro"><br><sub>Início e registro rápido</sub></td>
    <td align="center"><img src="apps/mobile/store-assets/capturas/pt-BR/02-linha-do-tempo.jpg" width="210" alt="Linha do tempo de registros diários"><br><sub>Linha do tempo</sub></td>
    <td align="center"><img src="apps/mobile/store-assets/capturas/pt-BR/03-resumo.jpg" width="210" alt="Configuração do resumo para consulta com perguntas"><br><sub>Resumo e perguntas</sub></td>
    <td align="center"><img src="apps/mobile/store-assets/capturas/pt-BR/04-pdf.jpg" width="210" alt="PDF descritivo pronto para levar à consulta"><br><sub>PDF para consulta</sub></td>
  </tr>
</table>

*Capturas geradas a partir de dados fictícios de demonstração.*

## Principais recursos

- **Privacidade por padrão (offline e local-first):** banco local SQLite cifrado no dispositivo, sem servidores externos, anúncios ou rastreadores.
- **Registro rápido do dia a dia:** categorias de alimentação, dor/desconforto, emoções, sono, evacuação, banho/higiene, comunicação e conquistas, com marcação explícita de dias sem crises.
- **Linha do tempo pesquisável:** filtros por período e categoria, busca textual tolerante a acentos e notas de mudanças na rotina.
- **Resumo descritivo em PDF:** gera documento autocontido para levar a médicos e terapeutas — apresentando apenas fatos registrados, sem sugerir causa ou diagnóstico — acompanhado das perguntas do responsável.
- **Backup cifrado portátil:** exportação e restauração com senha definida pelo usuário e suporte a **pt-BR**, **en** e **es**.

## Estrutura e desenvolvimento

Monorepo gerenciado com `pnpm` workspaces:

```text
apps/mobile      aplicativo Expo / React Native (iOS e Android)
apps/site        site estático bilíngue/trilíngue (afetilu.vercel.app)
packages/core    domínio, validação, exportação, backups e i18n compartilhados
ferramentas/     geradores de ícone, áudio, cenários 3D e capturas de loja
```

```powershell
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
```

## Apoio

O Afetilu é gratuito e continua gratuito. Quem quiser apoiar o projeto pode usar o botão **Sponsor** deste repositório (GitHub Sponsors). É totalmente voluntário: o app não pede doação nem muda nada para quem apoia.

## Licença

[MIT](LICENSE). Sons, modelo do slime e cenários são gerados pelos scripts em `ferramentas/`; os cenários usam modelos CC0 da [Kenney](https://kenney.nl).
