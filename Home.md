# Documentação do Projeto
## Declaração do problema
Estudantes de universidades enfrentam dificuldade de encontrar vagas de estágios para inserção na área que pretendem seguir. Isso se deve a:
  * Pouca ou nenhuma comunicação entre o ambiente corporativo com o ambiente acadêmico.
  * Dificuldade da vaga de alcançar o público correto.
  * Informações dispersas e incoerentes.
  * Dificuldade de participação do processo seletivo
  * Pouca transparência da empresa durante o processo.
## Declaração da solução
Desenvolvimento de uma plataforma centralizada que conecte o ambiente acadêmico e corporativo, facilitando a comunicação dos stakelholders com os estudantes, e permitindo a divulgação e candidatura em processos seletivos de estágio, com total transparência e facilidade.
## Requisitos Funcionais
* Cadastro e autenticação de usuários.
* Criação e divulgação de vagas.
* Candidatura de vagas
* Cadastro e Edição de currículo
* Acompanhamento de candidaturas e do processo seletivo
* Filtragem (curso, tipo de vaga, etc)
* Comunicação direta entre as partes envolvidas.
## Requisitos não funcionais
* O tempo de carregamento das páginas deve se inferior a 2 segundos em conexões médias (4G ou banda larga de 10Mbps).

* A plataforma deve permitir o aumento da capacidade (usuários simultâneos e volume de dados) por meio de instâncias adicionais de servidores, sem reestruturação da arquitetura.

* Suportar pelo menos 10.000 usuários cadastrados e 100 acessos simultâneos ativos sem degradação perceptível no desempenho.

* As consultas a vagas e perfis devem ser otimizadas via indexação de banco de dados para garantir agilidade nos filtros e buscas.

* Todos os dados sensíveis (senhas, dados pessoais, mensagens) devem ser armazenados com criptografia AES-256 e transmitidos por HTTPS (SSL/TLS 1.2 ou superior).

* Implementar autenticação com hashing de senha (bcrypt) e suporte a recuperação de conta via e-mail/token.

* Estudantes, empresas e docentes devem ter permissões distintas de acesso e manipulação de dados.

* O sistema deve permitir que usuários solicitem exclusão total de seus dados conforme LGPD.

* O sistema deve ser construído com separação clara entre frontend, backend e banco de dados, utilizando boas práticas de Clean Architecture.

* Pelo menos 70% de cobertura de testes unitários nas funcionalidades críticas (cadastro, candidatura, publicação de vagas).

* Envio de notificações por e-mail transacional (via SendGrid, Mailgun ou similar) com logs e status de entrega.
