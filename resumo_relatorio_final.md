# Resumo relatório final

*Aiara: Uma Exploração Preliminar Rumo a uma Consciência Artificial para a Saúde dos Rios, uma Experiência Investigativa para Estudantes Mediada por Professores na Bacia do Tietê*

Trabalho de Conclusão de Curso (TCC) em Ciência da Computação, Universidade Paulista, Campinas, 2026.

Autores: Leonardo Borges · Danilo Teixeira · Bruna Mello · Geraldo Aguiar 

## Nota de contexto

Como requisito da Universidade, o TCC de Ciência da Computação é composto por uma monografia e por um software funcional que responda a um problema real de alguma instituição da sociedade civil. A instituição que nos abriu as portas para colaboração foi a Fundação SOS Mata Atlântica (SOSMA), por meio de seu programa Observando os Rios. Por isso, salvo falta de interesse da Fundação, toda a propriedade intelectual produzida na pesquisa fica à sua disposição, a quem agradecemos. Vale destacar também que o tempo dedicado ao projeto será computado como horas de extensão universitária (serviços à comunidade), obrigatórias para a colação de grau.

## Metodologia

Revisão de conceitos de tecnologia e monitoramento hidrológico; entrevistas semiestruturadas com especialistas; design thinking para definição de escopo e formulação de especificações; e desenvolvimento de um protótipo de software como prova de conceito.

Perfis entrevistados:

| Entrevistado          | Perfil                                         | Momento             |
| --------------------- | ---------------------------------------------- | ------------------- |
| Gustavo Veronesi      | Geógrafo, coordenador da área de água da SOSMA | Etapa inicial       |
| M.Sc. Marta Marcondes | Bióloga, docente e pesquisadora da USCS        | Etapa inicial       |
| Paola Samora          | Geógrafa, cofundadora do IPESA                 | Etapa inicial       |
| Dra. Paula Birocchi   | Oceanógrafa, docente e pesquisadora da USP     | Etapa intermediária |
| Marcos Sandrini       | Designer e desenvolvedor *frontend* sênior     | Etapa final         |

## Ideação, Idealização e Concepção

A pesquisa parte da questão de como tecnologias computacionais, em particular a inteligência artificial, podem promover o engajamento cidadão e qualificar o debate público sobre a saúde dos rios brasileiros. Na fase de descoberta, as três primeiras entrevistas com especialistas (Apêndices B, C e D) conduziram a uma concepção idealizada da Aiara, cujo nome remete à Iara, figura do folclore brasileiro: uma "consciência" artificial dedicada à proteção dos rios, de trato amigável e humanista. Em sua formulação ideal, ela analisaria cientificamente dados de estações de monitoramento, imagens de satélite, notícias e produção científica, e se relacionaria com o cidadão de modo reativo (chat) e proativo (e-mails e publicações, sempre sob supervisão humana). Com base nessa visão, previu-se para o protótipo um agregador de dados, inicialmente com CETESB e Observando os Rios, cujas informações seriam sintetizadas por modelos de linguagem, mediante *prompts* predefinidos por especialistas, em um "*most relevant data*" por ponto de monitoramento e, depois, por recurso geográfico, de forma recursiva. Esses resumos, que determinariam a saúde de cada rio, alimentariam um portal responsável por orquestrar a interface, abstraindo a complexidade das análises.

Na fase de definição, considerando o prazo e os recursos disponíveis, o escopo foi redirecionado: concluiu-se que alcançar o cidadão comum exigiria, antes, alcançar os estudantes. Esse público aprende com facilidade, representa os cidadãos do futuro e dispõe de um referencial consolidado de comunicação, o dos livros didáticos. A Aiara passou, assim, a ser concebida como ferramenta educacional complementar, a ser utilizada por professores do Ensino Fundamental II e do Ensino Médio com suas turmas em laboratórios de informática. Seu propósito é diversificar a rotina escolar e complementar o conteúdo dos livros didáticos, favorecendo o tratamento de temas de geografia, biologia, química e interação com inteligência artificial em sala de aula, no contexto da saúde dos rios.

A delimitação do público também atende a uma razão estratégica de sustentabilidade. A operação de um produto educacional desta natureza implica custos recorrentes, como infraestrutura e serviços de IA. Embora ainda não seja possível quantificá-los com precisão, o que demanda pesquisa específica, há razões para formular a hipótese de que sejam acessíveis (inferiores a US$ 1 por aluno) e decrescentes com o aumento do número de usuários. Em contrapartida, há potencial de retorno financeiro: o produto poderia ser oferecido a redes de ensino públicas e privadas mediante um valor por aluno (R$ X), recursos que financiariam seu aprimoramento rumo à Aiara idealizada, uma consciência artificial sofisticada dos rios, capaz de avaliar continuamente os dados de monitoramento e aberta a todos os cidadãos. Quanto às redes públicas, recomenda-se investigar a legislação que simplifica convênios do Estado na área de ensino com instituições sem fins lucrativos, como a SOSMA.

## Implementação

O protótipo beta da Aiara oferece aos estudantes uma experiência retrofuturista inspirada em videogames, estruturada em missões propostas pelos professores, como questões a investigar e a responder. Os docentes contam com uma área de gestão separada da interface dos estudantes, protegida por autenticação. Em atenção à LGPD e ao ECA Digital, adotou-se o princípio da minimização de dados: os estudantes não informam nome, telefone nem e-mail, e acessam o sistema por código da turma, mascote e PIN, o que configura pseudonimização, e não anonimato. As mensagens do *chat* são excluídas após sete dias, e os professores podem consultar as interações dos alunos com a IA e as respostas produzidas.

O educador habilitado pela SOSMA cadastra a turma e define uma trilha de missões, composta por questões a serem investigadas pelos estudantes. Concluído o cadastro, o sistema gera um código aleatório (formato XXX-XXXX-XXXX), apresentado também na forma de link e QR Code. Para ingressar, o estudante informa esse código, escolhe um "mascote guia", um animal da Mata Atlântica que substitui o nome de usuário, e cria um PIN numérico de quatro a seis dígitos. Essa solução dispensa nome e e-mail: nos acessos seguintes, a identificação se dá pelo código da turma, pelo mascote e pelo PIN.

A interface do estudante reúne, em um único painel, um mapa interativo com geometrias vetoriais extraídas de bases públicas, leituras de monitoramento apresentadas por fonte, informações científicas e um *chat* com a personagem Aiara. O uso se organiza em dois modos. No Modo Investigação, o estudante responde às missões estabelecidas pelo professor, e o mapa, os indicadores e o *chat* se ajustam ao contexto da missão ativa. No Modo Livre, a missão é pausada e o estudante navega pelos mapas e dados por conta própria, o que favorece a exploração autônoma.

A heterogeneidade das fontes impôs desafios técnicos ao agregador de dados. A API do HidroWeb (ANA) disponibilizava, para a Bacia do Tietê, dados desatualizados, pois a contribuição da CETESB ao sistema foi interrompida em 2023. Optou-se, então, por consultar diretamente a CETESB por meio do sistema InfoÁguas, que não dispõe de API e dificulta a recuperação programática. Superamos o obstáculo com *web scraping*, mas a solução tem uma fragilidade: sem uma API confiável, qualquer mudança sem aviso no sistema ou no *layout* das fontes interrompe a atualização dos dados e exige intervenção no código-fonte.

Além da fragilidade no fornecimento dos dados, a entrevista com a Dra. Paula Birocchi (Apêndice E), conduzida em etapa intermediária da investigação, aprofundou duas questões: a educação ambiental e os cuidados necessários para interpretar dados de fontes distintas. Segundo a entrevistada, comparar séries exige compatibilidade temporal, espacial e metodológica, o que torna complexa a avaliação confiável da saúde de um rio, mesmo fazendo uso de APIs de IA. Embora seja plausível acreditar que essa análise se torne viável no futuro, atualmente é mais prudente limitar-se a mostrar os dados coletados e recorrer a relatórios técnicos oficiais para conclusões. Por essas razões, o plano original do *most relevant data* produzido por IA foi abandonado em favor de um produto alinhado ao conteúdo dos livros didáticos.

A etapa final contou com uma quinta entrevista, com o designer e desenvolvedor *frontend* sênior Marcos Sandrini (Apêndice F), que ofereceu contribuições para discussões futuras sobre gamificação, organização das missões e escolhas tecnológicas para a evolução da plataforma. A versão beta está publicada em https://aiara.live, mas sua disponibilidade pública não substitui a validação: a Aiara é uma prova de conceito que ainda precisa ser testada com um grupo restrito de usuários reais e aprimorada em conjunto com educadores, sob supervisão de uma autoridade técnica, antes de um lançamento oficial. Este trabalho constitui uma contribuição exploratória à comunidade científica e uma proposta de projeto a ser avaliada pela SOSMA no futuro próximo.