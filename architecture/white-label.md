# White label

## Configuração por tenant

Branding inclui nome, logos claro/escuro, favicon, cores semânticas, domínio, remetente e templates de e-mail. Assets são versionados e servidos por URL assinada/CDN. Cores passam por validação de formato e contraste.

O Material Design do Traccar Web é a base visual do produto. White label muda a identidade da marca por meio do tema Material UI e dos assets, sem criar uma experiência diferente e inconsistente para cada tenant.

## Resolução de marca

O host é normalizado e consultado em tabela de domínios verificados. A resposta pública de bootstrap contém apenas dados visuais seguros. Hosts desconhecidos usam a marca DMA; nenhuma configuração sensível é exposta.

## Traccar Web

Manter fork com mudanças mínimas: assets, textos, bootstrap de tema e integração de autenticação. Evitar alterações profundas no motor de mapas para facilitar merge de versões upstream. Cada release registra a versão base do Traccar.

## Mobile

No MVP existe um app DMA System baseado no Traccar Manager, configurável em runtime para marca e servidor autorizado. Ícone, nome de loja, bundle ID e splash não mudam em runtime. Apps individuais por tenant exigem pipeline de build, credenciais, bundle IDs, política de lojas e custo operacional próprios.

## Domínios e e-mail

Domínio só fica ativo depois de verificação de propriedade e TLS emitido. Remetente customizado depende de SPF/DKIM/DMARC. Falha de domínio nunca deve redirecionar para tenant incorreto.
