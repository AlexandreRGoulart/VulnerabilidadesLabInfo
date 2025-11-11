
# Vulnerabilidades e Respostas

Yan Kayo Dias Da Cruz\
Alexandre Rezende Goulart\

INTRODUÇÃO\
Esse trabalho corresponde a o incidente real ocorrido no laboratório de informática, que envolveu um acesso não autorizado via SSH à máquina principal do laboratório, por meio da rede local, utilizada por alunos e professores para fins acadêmicos. 
O objetivo aqui é atuar como uma equipe de consultoria em segurança, encontrando cinco vulnerabilidades no ambiente em questão (laboratório de informática) detalhá-los, apresentando um diagnóstico completo e um plano de ação robusto para a universidade. 
 
METODOLOGIA \
	 A metodologia deste trabalho se concentrou na investigação de um incidente de segurança ocorrido no laboratório de informática, com ênfase em encontrar vulnerabilidades  e prevenir as máquinas do laboratório contra tais vulnerabilidades. O primeiro passo envolveu a coleta de dados sobre o ambiente, como a estrutura da rede, os sistemas utilizados e suas políticas de acesso. Em seguida, foram examinados os registros de autenticação para uma visão mais clara da origem e a metodologia da invasão via SSH. Com essas informações, foram identificadas as principais vulnerabilidades de segurança e avaliado o risco associado a cada uma, levando em conta tanto o impacto quanto a probabilidade de exploração. Por último, foi desenvolvido um plano de ação que inclui medidas técnicas e administrativas destinadas a fortalecer a segurança do ambiente, fundamentado em boas práticas e normas de segurança da informação, como a ISO/IEC 27001 e o NIST. 

RESULTADOS\

# Análise de Vulnerabilidades e Vetores de Ataque\

	1.1 Identificação de Vulnerabilidades\
	
Ao analisar o incidente ocorrido no laboratório foi possível identificar diversas vulnerabilidades que facilitam o acesso não autorizado via SSH. Entre as vulnerabilidades destacam-se uso de senhas fracas ou previsíveis pelos usuários, a ausência de autenticação de dois fatores e a permissibilidade do ambiente de rede que permite a comunicação aberta entre as máquinas e os servidores. Mesmo que o SSH seja um protocolo reconhecido pela sua segurança ele pode se tornar um vetor de ataque significativo quando suas configurações são inadequadas, como no caso do login remoto do root estar habilitado e não haver restrições de IP para acesso externos.

  1.2 Análise dos Vetores de Ataque\
  
	Na invasão, o invasor usou múltiplas técnicas e vetores de ataque. A pensamento lógico foi empregada na obtenção de credenciais, seja por observação direta ou por informações acessíveis aos usuários, mostrando a vulnerabilidade humana no contexto de segurança. ao utilizar o SSH para acessar remotamente a máquina principal do laboratório, constituiu- se o principal ponto de entrada, para que o invasor explorasse falhas  de configuração e senhas frágeis para obter um elevado privilégio no sistema. Em seguida, pode-se caracterizar o ocorrido como um ataque multifacetado, quando o invasor realizou manipulações nos recursos do laboratório, também demonstrando ser capaz de explorar de forma coordenada, tanto vulnerabilidades humanas quanto técnicas do sistema
  
  1.3  Mapeamento de Vulnerabilidades\
  
A análise de vulnerabilidades revelou fragilidades significativas que permitiram ao atacante contornar as medidas de segurança existentes. Entre as fragilidades mais notáveis, destaca a falta de segurança na rede interna, que permitiu o acesso aos servidor principal a partir de qualquer dispositivo conectado na rede. Além disso, a ausência de atualizações constantes de segurança e de sistema deixou o ambiente vulnerável a ataques conhecidos. A falta de monitoramento centralizado também dificultou a detecção antecipada das atividades maliciosas. Práticas administrativas inadequadas, como o compartilhamento de senhas e falta de treinamento em segurança para os usuários, aumentaram ainda mais os riscos e facilitaram o acontecimento. Esse conjunto de vulnerabilidades ressalta a necessidade urgente de uma abordagem de segurança abrangente que combine medidas técnicas, procedimentais e de treinamento para proteger os ativos do laboratório.

# Análise Forense Digital e Resposta a Incidentes \


No meio digital a analise florense tem como objetivo preservar, identificar e examinar evidencias sobre o dado incidente de segurança ocorrido, garantindo a reconstrução dos eventos  de forma detalhada, por meio da integridade das informações que foram coletadas. E assim obtendo a validade técnica e legal das evidencias, e para isso é fundamental que o processo seja conduzido seguindo padrões de resposta a incidentes e investigação digital   adotados internacionalmente.

  2.1 Cadeia de custódia\
  
a cadeia de custodia é um dos pilares da pericia digital, porque garante a integridade das evidencias coletadas e provam que durante a investigação não houve nenhuma alteração.  Portanto neste caso, o método padrão empregado inclue a criação de forma imediata de uma cópia florense do disco da maquina invadida, utilizando ferramentas que permitem de bits do hardware, como dd,FTK imager e Autopsy. Apos a copia o disco original é lacrado e armazenado em um lugar seguro, e a copia feita anteriormente, é levada para análise. Alem disso durante a investigação, coleta e análise de dados, devem ser documentados, registrando horários, data, procedimentos adotados e  responsaveis. Tal registro detalhado  é essencial para que em um processo judicial  as evidencias sejam aceitas e garante sua confiabilidade e rastreabilidade.

	2.2 Analise de logs \
	
Na analise de logs, o ponto central na identificação de atividades relacionadas ao ataque, são os registros de autentificação e eventos. entre eles os arquivos mais relevantes são o /var/log/auth.log, quem contem tentativas bem sucedidas e falhas de logins com SSH,  /var/log/syslog e  /var/log/messages que alem de registrar possíveis execuções de comandos suspeitos, também registram eventos do sistema, o caminho /var/log/secure, que mostra detalhes de escalonamento de privilégios e acessos remotos
	Também existem os comandos de filtragem, que são muito importantes para extrair informações como o endereço de ip do invasor datas e horários da invasão e a vítima, possibilitando identificar padrões de logins suspeitos, rastrear atividades e relacionar eventos no tempo em que ocorreram. Porém, além desses comandos também podem ser empregados ferramentas como Splunk, ELK Stack, Wazuh e wireshark, para uma analise mais profunda e geração de documentos mais detalhados. 

	Segundo as informações adquiridas, a linha do tempo dos eventos do incidente, deve reconstruída pelo analista forense, deve ser identificado o momento exato do acesso do invasor, suas ações e quais sistemas ou arquivos foram manipulados, ou seja de forma estruturada, para garantir o entendimento técnico, e fornece informações sólidas, para tomada de decisões corretivas e para adoção de medidas para a prevenção de outros incidentes como esse.
	
# Análise de riscos e impactos\

O incidente ocorrido no laboratório de informática gerou consequências relevantes tanto para a universidade quanto para as pessoas envolvidas. A análise dos riscos e impactos permite entender melhor a gravidade do caso e os danos que ele causou, servindo de base para a adoção de medidas mais eficazes de prevenção e correção.

	3.1 Impacto institucional\
	
	o ataque afetou diretamente a imagem e a credibilidade da universidade. A invasão de um sistema acadêmico evidenciou falhas na proteção dos dados e na gestão da segurança da informação, o que pode abalar a confiança de alunos, professores e funcionários na estrutura tecnológica da instituição. Além disso, o incidente trouxe custos financeiros e operacionais, como a necessidade de reparar sistemas, recuperar dados e reforçar os mecanismos de segurança. A universidade também precisará revisar suas políticas internas, aprimorar o controle de acesso e investir em treinamentos e conscientização sobre boas práticas digitais. Dependendo da gravidade da exposição de dados, ainda há a possibilidade de implicações legais, especialmente em relação à Lei Geral de Proteção de Dados (LGPD)
	
	3.2 Impacto humano\
	
No aspecto humano, o impacto foi igualmente significativo. O professor envolvido teve sua privacidade violada e sua reputação colocada em risco, o que pode gerar sentimentos de constrangimento, injustiça e perda de confiança. A exposição pública de um caso dessa natureza tende a causar abalo emocional, estresse e até desmotivação profissional. É fundamental que a instituição trate o caso com ética e transparência, oferecendo apoio e esclarecimentos adequados para evitar julgamentos precipitados ou danos morais.

De forma geral, o incidente mostrou que falhas de segurança não afetam apenas sistemas e dados, mas também pessoas e relacionamentos dentro da instituição. Por isso, a resposta a esse tipo de ocorrência deve envolver não só ações técnicas, mas também cuidado humano e uma gestão responsável da comunicação e das consequências do evento.

# IDENTIFICAÇÃO DE VULNERABILIDADES \

Durante a análise do laboratório de informática, identificou-se um conjunto de vulnerabilidades de configuração que contribuíram significativamente para a ocorrência do incidente. 
A primeira delas é o uso de uma senha única e compartilhada entre todos os usuários. Essa prática elimina a responsabilidade individual e torna o sistema incapaz de diferenciar acessos legítimos de acessos não autorizados, facilitando o comprometimento das contas. A vulnerabilidade poderia ser evitada com a implementação de senhas individuais, complexas e de uso exclusivo para cada usuário, combinadas com políticas de troca periódica e obrigatoriedade de complexidade, garantindo que cada acesso seja rastreável e seguro.
Outra falha relevante identificada foi a configuração insegura do sudo, possivelmente ajustada para permitir que usuários comuns obtivessem privilégios administrativos sem necessidade de autenticação adicional, utilizando a diretiva NOPASSWD no arquivo /etc/sudoers. Essa configuração concede poderes de superusuário irrestritos a qualquer pessoa que possua acesso à conta, permitindo que uma exploração simples se transforme em controle total do sistema. A mitigação dessa vulnerabilidade exige que apenas administradores possuam acesso ao sudo, mantendo sempre a exigência de autenticação para cada execução de comando crítico, garantindo que a elevação de privilégios seja controlada e auditável.

Também foi identificada a presença de serviços de rede desnecessários habilitados, como SSH, CUPS ou outros serviços padrão do sistema. Cada serviço ativo representa uma superfície de ataque adicional, e qualquer falha ou vulnerabilidade desses serviços pode ser explorada por um invasor para obter acesso remoto ou escalar privilégios. Para reduzir esse risco, é recomendado desativar todos os serviços que não sejam essenciais, revisar periodicamente as portas abertas e monitorar constantemente a utilização de cada serviço, garantindo que apenas os recursos realmente necessários estejam expostos à rede.

Outra vulnerabilidade observada é a ausência de um mecanismo de atualização automática ou de uma política formal de atualizações. Sistemas que permanecem desatualizados ficam expostos a falhas de segurança já conhecidas e exploráveis. Essa lacuna poderia ser eliminada com a implementação de rotinas de atualização automática, aliadas a políticas de patch management que garantam a aplicação rápida de correções críticas e a manutenção de todo o ambiente seguro e alinhado com as melhores práticas.

Por fim, foi constatada a falta de criptografia no sistema de arquivos, comum em instalações padrão de laboratórios. Sem criptografia de disco completo, qualquer pessoa com acesso físico à máquina ou ao armazenamento pode iniciar o sistema por meio de um dispositivo externo e acessar, copiar ou alterar os dados armazenados, incluindo arquivos dos usuários e logs críticos do sistema. A prevenção dessa vulnerabilidade envolve a utilização de criptografia de disco, como LUKS, associada a políticas de segurança física das máquinas, garantindo que dados sensíveis permaneçam protegidos mesmo em caso de acesso físico indevido.

Essas vulnerabilidades evidenciam que a segurança do laboratório não depende apenas de tecnologias avançadas, mas também de configurações adequadas, políticas bem definidas e manutenção contínua. A adoção de medidas preventivas, como senhas fortes e individuais, controle rigoroso de privilégios, desativação de serviços desnecessários, atualizações regulares e criptografia de dados, contribui significativamente para reduzir a superfície de ataque e fortalecer a proteção do ambiente frente a incidentes futuros.

# CONCLUSÃO\

 O incidente no laboratório de informática mostrou como pequenas falhas de segurança podem ter grandes consequências. O uso de senhas compartilhadas, configurações incorretas e a falta de autenticação adequada facilitaram o acesso indevido e evidenciaram a importância de uma gestão mais cuidadosa da segurança digital.
 
Durante a análise, ficou claro que a proteção dos sistemas não depende apenas de tecnologia, mas também de boas práticas e da conscientização das pessoas que os utilizam. Seguir normas reconhecidas, como a ISO/IEC 27001 e o NIST, ajuda a manter processos mais seguros e a reduzir vulnerabilidades que podem ser exploradas facilmente.

Também foi possível perceber que investir em treinamento e atualização constante é essencial para evitar que situações semelhantes se repitam. Medidas simples, como revisar permissões, atualizar sistemas e adotar senhas fortes e individuais, já representam um grande avanço na prevenção de incidentes.

Mesmo sendo um estudo focado em um único caso, ele serve de aprendizado e base para futuras melhorias nas políticas internas da instituição. De forma geral, este trabalho reforça que a segurança da informação é um esforço coletivo — depende de tecnologia bem configurada, pessoas conscientes e processos bem definidos para garantir um ambiente acadêmico mais seguro e confiável.











 




