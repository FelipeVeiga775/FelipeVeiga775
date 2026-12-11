# Oi, eu sou o Felipe Veiga 👋

Desenvolvo aplicações em **Java** e uso **Python** para estudar redes de computadores. No ICMPMaster, trabalhei com minha equipe em uma pergunta prática: dá para perceber que uma conexão está piorando antes que ela falhe?

[Projetos](#projetos) · [Linguagens](#linguagens) · [Todos os repositórios](https://github.com/FelipeVeiga775?tab=repositories)

## Projetos

<details open>
<summary><strong>🌐 ICMPMaster · Preditor de qualidade da rede</strong> · Python · Projeto em equipe</summary>

Um ping de 280 ms pode ser comum em um caminho de rede e sinal de problema em outro. Por isso, comparamos cada medição do **RIPE Atlas** com o histórico daquele caminho. A árvore de decisão usa as mudanças de latência e a perda de pacotes para estimar a condição da conexão cerca de **12 minutos à frente**: **OK**, **RISCO** ou **FALHA**. O dashboard em Streamlit permite explorar as medições e previsões.

[Ver meu fork](https://github.com/FelipeVeiga775/icmpmaster) · [Abrir o repositório da equipe](https://github.com/HenriqueUBC/icmpmaster)

</details>

<details>
<summary><strong>💈 Gerenciamento de barbearia</strong> · Java</summary>

Um cliente escolhe o serviço, o barbeiro e o horário. A agenda precisa levar em conta quem vai atender e se aquele horário já está ocupado. Separei as regras de agendamento dos menus de cliente, barbeiro e administrador para que cada perfil possa trabalhar com a mesma agenda.

[Explorar o projeto](https://github.com/FelipeVeiga775/Gerenciamento-de-barbearia) · [Ver as regras de agendamento](https://github.com/FelipeVeiga775/Gerenciamento-de-barbearia/blob/main/src/Service/AgendamentoService.java)

</details>

<details>
<summary><strong>📡 Detecção de intrusões em redes</strong> · Python</summary>

Quais ataques um modelo deixa passar? No estudo com o conjunto de dados UNSW-NB15, comparamos Decision Tree, Random Forest e XGBoost. A matriz de confusão permite investigar dois erros com consequências diferentes na prática. Um deles deixa um ataque passar despercebido. O outro gera um alerta para tráfego normal.

[Ler o artigo](https://github.com/FelipeVeiga775/Artigo_preditor_redes/blob/main/artigo-preditor-falhas/preditor_site/preditor_site/docs/artigo.md) · [Ver o treinamento dos modelos](https://github.com/FelipeVeiga775/Artigo_preditor_redes/blob/main/artigo-preditor-falhas/src/treinar_modelos.py)

</details>

<details>
<summary><strong>🎧 Aplicativo de streaming de música</strong> · Java</summary>

Usei músicas, playlists e contas gratuitas e premium para praticar orientação a objetos. Um jeito de explorar o código é começar pela classe de usuário e comparar como cada tipo de conta foi implementado.

[Explorar o projeto](https://github.com/FelipeVeiga775/Aplicativo-de-Streaming) · [Comparar as classes](https://github.com/FelipeVeiga775/Aplicativo-de-Streaming/tree/main/src)

</details>

## Linguagens

**Java é minha linguagem mais utilizada.** Ela representa **68,3%** dos bytes de código identificados pelo GitHub nos meus projetos públicos de código, excluindo forks. É a linguagem principal do sistema de barbearia e do aplicativo de streaming.

| Linguagem | Bytes de código | Onde aparece |
| --- | ---: | --- |
| Java | 87.690 | Sistema de barbearia e aplicativo de streaming |
| Python | 22.157 | Preparação dos dados, treinamento e avaliação dos modelos |
| HTML | 18.049 | Página do artigo sobre detecção de intrusões |
| JavaScript | 507 | Projeto do artigo |

<sub>Levantamento de 11/12/2026 com dados da API do GitHub. O ICMPMaster aparece nos projetos em destaque como colaboração e fica fora da contagem de linguagens.</sub>
