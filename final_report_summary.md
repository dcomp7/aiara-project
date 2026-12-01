# Final Report Summary

*Aiara: A Preliminary Exploration Toward an Artificial Consciousness for River Health, a Teacher-Mediated Investigative Experience for Students in the Tietê Basin*

Undergraduate Capstone Project (TCC) in Computer Science, Universidade Paulista, Campinas, 2026.

Authors: Leonardo Borges · Danilo Teixeira · Bruna Mello · Geraldo Aguiar

## Context Note

As a university requirement, the Computer Science capstone project consists of a monograph and a working piece of software that addresses a real problem of a civil society institution. The institution that opened its doors to our collaboration was the SOS Mata Atlântica Foundation (SOSMA), through its Observando os Rios ("Observing the Rivers") program. Therefore, unless the Foundation shows no interest, all intellectual property produced in this research is left at its disposal, and we are grateful to it. It is also worth noting that the time dedicated to the project will be counted as university extension hours (community service), which are mandatory for graduation.

## Methodology

Review of technology and hydrological monitoring concepts; semi-structured interviews with specialists; design thinking to define the scope and formulate specifications; and development of a software prototype as a proof of concept.

Interviewee profiles:

| Interviewee           | Profile                                                | Stage               |
| --------------------- | ------------------------------------------------------ | ------------------- |
| Gustavo Veronesi      | Geographer, water area coordinator at SOSMA            | Initial stage       |
| M.Sc. Marta Marcondes | Biologist, lecturer and researcher at USCS             | Initial stage       |
| Paola Samora          | Geographer, co-founder of IPESA                        | Initial stage       |
| Dr. Paula Birocchi    | Oceanographer, lecturer and researcher at USP          | Intermediate stage  |
| Marcos Sandrini       | Designer and senior *frontend* developer               | Final stage         |

## Ideation, Idealization and Conception

The research starts from the question of how computational technologies, in particular artificial intelligence, can promote citizen engagement and improve public debate on the health of Brazilian rivers. In the discovery phase, the first three interviews with specialists (Appendices B, C and D) led to an idealized conception of Aiara, whose name alludes to Iara, a figure from Brazilian folklore: an artificial "consciousness" dedicated to protecting rivers, with a friendly and humanistic manner. In its ideal formulation, it would scientifically analyze data from monitoring stations, satellite images, news and scientific literature, and would engage with citizens both reactively (chat) and proactively (e-mails and posts, always under human supervision). Based on this vision, the prototype was planned as a data aggregator, initially with CETESB and Observando os Rios, whose information would be synthesized by language models, using *prompts* predefined by specialists, into a "*most relevant data*" summary per monitoring point and, later, per geographic feature, in a recursive fashion. These summaries, which would determine the health of each river, would feed a portal responsible for orchestrating the interface, abstracting the complexity of the analyses.

In the definition phase, considering the available time and resources, the scope was redirected: it was concluded that reaching the ordinary citizen would first require reaching students. This audience learns easily, represents the citizens of the future, and has a well-established communication reference, that of textbooks. Aiara was thus conceived as a complementary educational tool, to be used by Middle School (Ensino Fundamental II) and High School (Ensino Médio) teachers with their classes in computer labs. Its purpose is to diversify school routine and complement textbook content, favoring the treatment of geography, biology, chemistry and interaction with artificial intelligence in the classroom, in the context of river health.

Narrowing the audience also serves a strategic sustainability purpose. Operating an educational product of this nature entails recurring costs, such as infrastructure and AI services. Although it is not yet possible to quantify them precisely, which requires specific research, there are grounds to hypothesize that they are affordable (below US$ 1 per student) and decrease as the number of users grows. On the other hand, there is potential for financial return: the product could be offered to public and private school systems for a per-student fee (R$ X), funds that would finance its improvement toward the idealized Aiara, a sophisticated artificial consciousness of rivers, capable of continuously evaluating monitoring data and open to all citizens. As for public school systems, it is recommended to investigate the legislation that simplifies State agreements in the field of education with non-profit institutions, such as SOSMA.

## Implementation

The beta prototype of Aiara offers students a retrofuturistic, video-game-inspired experience, structured around missions proposed by teachers, as questions to investigate and answer. Teachers have a management area separate from the student interface, protected by authentication. In compliance with the LGPD (Brazilian General Data Protection Law) and the ECA Digital (Brazil's digital child and adolescent protection statute), the principle of data minimization was adopted: students do not provide their name, phone number or e-mail, and access the system through a class code, a mascot and a PIN, which constitutes pseudonymization, not anonymity. Chat messages are deleted after seven days, and teachers can review students' interactions with the AI and the responses produced.

The educator authorized by SOSMA registers the class and defines a mission track, made up of questions to be investigated by the students. Once registration is complete, the system generates a random code (format XXX-XXXX-XXXX), also presented as a link and a QR Code. To join, the student enters this code, chooses a "guide mascot", an Atlantic Forest animal that replaces the username, and creates a numeric PIN of four to six digits. This solution dispenses with name and e-mail: on subsequent visits, identification is done through the class code, the mascot and the PIN.

The student interface brings together, in a single panel, an interactive map with vector geometries extracted from public databases, monitoring readings presented by source, scientific information and a *chat* with the character Aiara. Use is organized in two modes. In Investigation Mode, the student answers the missions set by the teacher, and the map, indicators and *chat* adjust to the context of the active mission. In Free Mode, the mission is paused and the student navigates the maps and data independently, which encourages autonomous exploration.

The heterogeneity of the sources posed technical challenges for the data aggregator. The HidroWeb API (ANA) provided outdated data for the Tietê Basin, since CETESB's contribution to the system was discontinued in 2023. It was therefore decided to query CETESB directly through its InfoÁguas system, which has no API and makes programmatic retrieval difficult. We overcame the obstacle with *web scraping*, but the solution has a weakness: without a reliable API, any unannounced change to the system or to the *layout* of the sources interrupts data updates and requires intervention in the source code.

Beyond the fragility in data supply, the interview with Dr. Paula Birocchi (Appendix E), conducted at an intermediate stage of the investigation, delved into two issues: environmental education and the care required to interpret data from different sources. According to the interviewee, comparing series requires temporal, spatial and methodological compatibility, which makes the reliable assessment of a river's health complex, even when using AI APIs. Although it is plausible to believe that such analysis will become feasible in the future, at present it is more prudent to limit ourselves to showing the collected data and to rely on official technical reports for conclusions. For these reasons, the original plan of AI-produced *most relevant data* was abandoned in favor of a product aligned with textbook content.

The final stage included a fifth interview, with Marcos Sandrini, a designer and senior *frontend* developer (Appendix F), who offered contributions for future discussions on gamification, mission organization and technological choices for the evolution of the platform. The beta version is published at https://aiara.live, but its public availability does not replace validation: Aiara is a proof of concept that still needs to be tested with a restricted group of real users and improved together with educators, under the supervision of a technical authority, before an official launch. This work is an exploratory contribution to the scientific community and a project proposal to be evaluated by SOSMA in the near future.
