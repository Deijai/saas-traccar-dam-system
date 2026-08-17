# Fluxo — cadastro do cliente final

1. Operador com `customers:create` cadastra pessoa/empresa no tenant atual.
2. API normaliza documento e contato, verifica duplicidade dentro do tenant e cria o customer.
3. Operador cria ou convida usuários e define acesso a veículos específicos.
4. Para acesso ao rastreamento, worker cria/atualiza usuário Traccar e permissões explícitas.
5. Convite de uso único permite definir senha e aceitar termos aplicáveis.
6. Primeiro login exibe somente veículos autorizados.

Erros no Traccar não apagam o customer: acesso fica `PENDING_SYNC`, com retry e indicação operacional.

