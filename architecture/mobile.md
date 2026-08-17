# Estratégia mobile

## MVP

Personalizar o Flutter `traccar-manager` como app DMA System para o usuário final consultar vehicles autorizados. Alterar marca, configuração segura de servidor, login, deep links, push, política de privacidade e assets de loja. Manter o fork próximo do upstream Traccar.

O `traccar-client` tem função diferente: enviar a localização do próprio celular como dispositivo. Só entra no produto mediante caso comercial específico.

## Configuração

- Ambientes possuem endpoints e projetos Firebase separados.
- Produção aceita somente endpoints HTTPS aprovados.
- Tokens/sessões ficam no secure storage.
- Branding runtime pode mudar cores/logos internos após bootstrap confiável.
- Nome, ícone, splash, package/bundle ID e listing exigem novo build.

## Publicação

Cada plataforma exige assinatura, conta, política de privacidade, declaração de coleta, screenshots, classificação, testes e rollout gradual. Credenciais de assinatura/loja ficam em secret manager/CI protegido. Push, universal/app links e certificados são validados por ambiente.

## White label futuro

Apps individuais por tenant exigem um manifesto versionado, bundle IDs exclusivos, assets aprovados, Firebase/APNs, pipeline parametrizado, automação de screenshots/listing, custo e suporte de versões. O plano comercial deve limitar esse recurso.

## Evolução React Native/Expo

Não reescrever apenas por preferência tecnológica. Primeiro definir matriz de paridade, performance de mapas/realtime, push, secure storage, background behavior, deep links, migração de usuários e custo de manter duas bases. Realizar proof of concept e migração gradual se os benefícios forem medidos.

## Qualidade e segurança

Testar instalação/upgrade, revogação, offline/reconnect, push, links, armazenamento, certificate/network failure, acessibilidade, Android/iOS e exclusão de conta. Não incluir segredo no bundle ou permitir servidor arbitrário no build de produção sem decisão explícita.

