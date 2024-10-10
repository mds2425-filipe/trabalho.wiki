1. Requisitos Funcionais de Sistema
Esses requisitos são a implementação técnica necessária para realizar as funcionalidades do sistema.

1.1. Gestão de Inscrições
O sistema deve implementar uma base de dados relacional (ex.: PostgreSQL, MySQL) para armazenar as informações de inscrição dos participantes, incluindo nome, contacto, status de pagamento e inscrição em torneios.
Deve existir uma API RESTful para permitir a inserção, atualização, remoção e consulta de inscrições no sistema.
Deve incluir um formulário de inscrição com validação de dados no lado cliente (ex.: JavaScript) e servidor (ex.: Node.js, Python).
1.2. Gestão de Pagamentos
O sistema deve integrar uma API de processamento de pagamentos (ex.: Stripe, PayPal) para lidar com os pagamentos externos à Universidade.
A lógica de pagamento deve garantir que as transações bem-sucedidas atualizem o status da inscrição em tempo real.
Deve implementar um sistema de notificação por e-mail, enviando confirmações automáticas após a conclusão do pagamento.
1.3. Gestão de Torneios
Deve haver uma estrutura de dados para gerir torneios (nome do torneio, horários, regras, número de participantes, status dos jogos).
O sistema deve permitir o gerenciamento de tabelas eliminatórias (brackets), com atualizações automáticas à medida que os jogos são concluídos.
Deve ser possível inserir e atualizar os resultados dos torneios através de uma interface de gestão exclusiva para organizadores.
1.4. Consulta de Resultados em Tempo Real
A lógica de atualização dos resultados em tempo real deve ser suportada por WebSockets ou uma tecnologia similar, permitindo que os utilizadores vejam atualizações imediatas.
Deve existir uma página de frontend (desenvolvida em frameworks como React, Vue.js ou Angular) para exibir os resultados dos torneios com consultas otimizadas ao banco de dados.
1.5. Relatórios e Exportação de Dados
O sistema deve implementar funcionalidades de exportação de dados (ex.: CSV, PDF) para listas de participantes, relatórios financeiros e resultados dos torneios.
Deve haver uma interface de consulta filtrável para que os administradores possam gerar relatórios personalizados com base em diferentes critérios (torneios, participantes, status de inscrição).

2. Requisitos Não Funcionais de Sistema
Os requisitos não funcionais estão relacionados ao desempenho, segurança, escalabilidade e outros aspetos técnicos que garantem que o sistema funcione de forma eficiente e segura.

2.1. Segurança
Autenticação e Autorização: O sistema deve utilizar autenticação baseada em tokens (ex.: JWT - JSON Web Tokens) para garantir que apenas utilizadores autenticados possam acessar funcionalidades restritas.
Os administradores, organizadores de torneios e participantes devem ter diferentes níveis de acesso.
Proteção de Dados: Todas as comunicações que envolvam dados sensíveis, como pagamentos, devem ser encriptadas via SSL (HTTPS).
Proteção contra Ataques: Implementar medidas de segurança contra ataques comuns, como SQL Injection, Cross-Site Scripting (XSS) e Cross-Site Request Forgery (CSRF).
2.2. Desempenho
Tempo de Resposta: O sistema deve garantir que as operações críticas (como inscrições e atualizações de resultados) tenham um tempo de resposta de no máximo 2 segundos.
Otimização de Consultas: As consultas ao banco de dados devem ser otimizadas para lidar com grande volume de dados (até 5000 participantes). Índices apropriados devem ser criados nas tabelas de banco de dados.
Caching: Implementar caching (ex.: Redis) para melhorar a performance de consultas frequentes, como visualização de resultados e listas de inscritos.
2.3. Escalabilidade
Escalabilidade Horizontal: O sistema deve ser capaz de escalar horizontalmente, permitindo adicionar mais servidores quando o número de utilizadores aumentar.
Load Balancing: Utilizar um sistema de balanceamento de carga (ex.: Nginx, AWS Elastic Load Balancing) para distribuir o tráfego de forma eficiente, especialmente em momentos de pico (durante o período de inscrições ou no decorrer dos torneios).
2.4. Disponibilidade
Alta Disponibilidade: O sistema deve ter alta disponibilidade, com uma meta de uptime de 99,9% durante o período crítico de inscrições e realização da LAN Party.
Failover: Implementar mecanismos de failover e redundância, para que o sistema continue a operar mesmo em caso de falha de um dos servidores.
Backup e Recuperação de Dados: Realizar backups automáticos regulares do banco de dados e garantir que o sistema tenha um plano de recuperação de dados em caso de falha catastrófica.
2.5. Manutenibilidade
Modularidade: O sistema deve ser desenvolvido de forma modular (ex.: arquitetura baseada em microserviços) para permitir a fácil adição de novas funcionalidades sem grandes mudanças no sistema existente.
Testabilidade: O código deve ser desenvolvido com testes automatizados (unitários e de integração), para facilitar a detecção de erros e garantir a estabilidade do sistema durante atualizações.
2.6. Compatibilidade
Cross-browser Compatibility: O frontend deve ser compatível com os principais navegadores (Chrome, Firefox, Edge, Safari).
Cross-platform Compatibility: O sistema deve ser responsivo e acessível em dispositivos móveis e desktop.
2.7. Usabilidade
Interface Simples: A interface deve ser fácil de usar, com navegação intuitiva e acessível para utilizadores com diferentes níveis de habilidade técnica.
Feedback ao Utilizador: O sistema deve fornecer feedback claro e imediato ao utilizador, como mensagens de erro ou confirmação de sucesso após cada ação.
2.8. Localização e Internacionalização
O sistema deve suportar múltiplos idiomas, caso seja necessário expandir o alcance para participantes internacionais.
A moeda e o sistema de pagamento devem estar configurados para suportar diferentes moedas, dependendo da origem dos participantes.
2.9. Conformidade com Regulamentações
Proteção de Dados: O sistema deve estar em conformidade com a GDPR (Regulamento Geral de Proteção de Dados) para proteger a privacidade dos participantes, garantindo que os dados pessoais sejam armazenados e processados de forma segura.
Política de Privacidade: Deve ser fornecida uma política de privacidade clara e acessível, informando os utilizadores sobre como seus dados serão usados e protegidos.