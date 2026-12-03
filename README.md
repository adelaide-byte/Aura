Aura

Assistente pessoal do estudante universitário. O Aura reúne faculdade, trabalho, vida social e lazer em um só lugar e mostra o que fazer primeiro. Descanso, família, lazer e trabalho são reservados antes, e os estudos entram no tempo livre que sobra.

Projeto acadêmico da disciplina Princípios de Administração II (CAD 077). Este repositório contém um protótipo interativo, em um único arquivo HTML.

Funcionalidades
Hoje: tarefas por prioridade, com urgência indicada por cor, ícone e palavra, contagem regressiva para a próxima prova e aviso da carga do dia.
Agenda: visões Semana, Mês e Dia. A visão Dia reúne aulas, estágio, deslocamento, provas e estudo, e permite cadastrar compromissos e atividades.
Materiais: base de conteúdos, exercícios, resumos e links por disciplina, com busca e modo de simulado (rascunho, resposta e acertos).
Carga: gráfico de horas por dia, limite diário configurável e sugestão de pausas quando há sobrecarga.
Foco: cronômetro com ciclos de estudo e pausa e registro de tempo por matéria.
Perfil: dados da conta e importação de atividades por arquivo.
Como usar
Abra o index.html no navegador, ou publique pelo GitHub Pages (Settings > Pages > Deploy from a branch > main > / (root)).
Na primeira vez, informe como quer ser chamado.

Não há instalação nem etapa de build.

Importação de atividades

No Perfil, é possível importar um arquivo .ics (exportado do Google Agenda) ou .csv com as colunas:

título; disciplina; AAAA-MM-DD; minutos de estudo; peso (%)

A conexão direta com o Google Classroom (login com Google e leitura da API) ainda não está implementada. Ela exige um ID de cliente OAuth e um endereço de hospedagem cadastrado no Google Cloud.

Dados e privacidade

Tudo fica salvo apenas no navegador de quem usa (localStorage). Nenhuma informação é enviada a servidores.

Identidade visual
Paleta de tons de areia, argila e madeira, com verde musgo (#4F6F52) como cor de ação e terracota (#B5654A) como acento.
Títulos em Fraunces e texto em DM Sans (Google Fonts).
Ícones próprios em estilo duotone.
Próximos passos
Login com Google e importação direta do Classroom.
Alertas e lembretes por notificação no celular.
Aplicativo móvel e sincronização entre dispositivos.
Modo escuro com seletor manual.
Tecnologias

HTML, CSS e JavaScript puros, sem dependências.
