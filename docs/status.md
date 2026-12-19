# Estado do serviço

Esta página distingue a documentação publicada do estado operacional efetivamente confirmado.

## Serviço

- Produto: Central Macatuba - ID.
- Issuer padrão documentado: `https://id.centralmacatuba.qzz.io`.
- Protocolos: OpenID Connect e OAuth.
- Estado em 19/12/2026: o serviço foi **implantado em produção**, com abertura pública programada para o lançamento da Central Macatuba em **19/12/2026, às 19h (horário de Brasília)**. Antes desse horário, o acesso público ao issuer e ao portal pode permanecer restrito; a partir da abertura, os metadados de descoberta publicados pelo issuer são a fonte de verdade para endpoints e capacidades.
- Clientes oficiais registrados: `Central Macatuba - HOST`, `Central Macatuba - Telegram BOT`, `Central Macatuba - Admin`, `Central Macatuba - Discord BOT`, `Central Macatuba - CLI`, `Central Macatuba - Cloudflare Access` e `Central Macatuba - Mcraft`. O cliente da Wiki ainda não foi registrado. O registro de um cliente não significa, por si só, que a homologação de ponta a ponta da respectiva integração esteja concluída.
- Homologação: a homologação de ponta a ponta dos fluxos dos clientes oficiais está em andamento após a abertura pública. Esta página será atualizada a cada marco confirmado.
- Registro de aplicações: novas solicitações podem ser enviadas pelo portal de aplicações a partir da abertura pública, sujeitas a revisão. Aprovação e provisionamento são etapas distintas e podem ocorrer de forma gradual durante a homologação.
- Scopes: o catálogo permanece fechado e inalterado — somente `openid`, `profile`, `email` e `offline_access`.

## Importante

A documentação pública não é um monitor de disponibilidade em tempo real. Consulte os metadados de descoberta diretamente no issuer e verifique o fluxo de integração no ambiente autorizado antes de liberar uma aplicação.

Não considere uma funcionalidade pronta para produção apenas porque há uma página explicativa, nem uma integração homologada apenas porque o cliente está registrado. A disponibilidade de provedores externos, a revisão jurídica, as configurações operacionais e a homologação em andamento podem impor restrições adicionais.

## Atualizações

Alterações de endpoints, scopes ou capacidades devem ser refletidas nesta documentação e nos metadados publicados pelo serviço.
