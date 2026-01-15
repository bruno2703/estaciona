LISTA DE BUGS E TAREFAS PRIORITÁRIAS
O código atual apresenta os seguintes erros que precisam ser corrigidos. Analise o código fornecido para resolver estes pontos:

Bypass de Autenticação (CONCLUÍDO):

Problema: Ao iniciar o Backend e o Frontend, a aplicação já carrega em estado "logado", ignorando a tela de login.

Objetivo: Forçar o redirecionamento para o login se não houver token/sessão válida.

Inconsistência de Roles (Permissões) (CONCLUÍDO):

Problema: O usuário Admin não consegue alterar configurações (parking_config).

Causa Raiz Provável: Inconsistência de nomenclatura entre o Banco de Dados e o Código (Enum/Constants).

Detalhe: O código pode estar esperando ROLE_ADMIN, Admin_Rule ou similar, mas o banco usa ADMIN. Verificar onde a role é setada e padronizar.

Nota SQL: Foi rodado um update manual: UPDATE users SET role = 'ROLE_ADMIN' WHERE username = 'admin';. O código deve refletir isso.

Lógica de Redução de Vagas (Soft Delete) (CONCLUÍDO):

Problema: Ao diminuir a quantidade de vagas na configuração, o sistema está excluindo registros da tabela parking_slots.

Objetivo: Alterar a lógica para apenas desativar a vaga (setar active = false) em vez de deletar o registro, preservando histórico.

Bug de Renderização (Frontend) (CONCLUÍDO):

Problema: Os ícones/cards das vagas na tela de visualização não atualizam dinamicamente conforme a configuração. Exemplo: Configurar 100 vagas não faz aparecer 100 ícones.

Objetivo: Garantir que o loop de renderização do front respeite o total_slots ou a contagem da tabela parking_slots.